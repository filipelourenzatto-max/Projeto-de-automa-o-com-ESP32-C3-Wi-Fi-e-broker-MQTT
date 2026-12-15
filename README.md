#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>
#include <Wire.h>
#include <RTClib.h>
#include <U8g2lib.h>
#include <time.h>

// ====================== CONFIGURAÇÕES ======================
const char* WIFI_SSID      = "NOME_DA_REDE";
const char* WIFI_PASSWORD  = "SENHA_DA_REDE";

const char* MQTT_BROKER    = "192.168.0.179";   // IP do broker (Mosquitto na TV box)
const int   MQTT_PORT      = 1883;
const char* MQTT_CLIENT_ID = "esp32c3-sala-01";
const char* TOPIC_BASE     = "casa/esp32c3/sala";
const char* TOPIC_COMANDO  = "casa/esp32c3/sala/comando";

// Pinos
#define DHT_PIN   4
#define DHT_TYPE  DHT11
#define RTC_SDA   8
#define RTC_SCL   9
#define OLED_SCL  6   // confira no esquema da sua placa
#define OLED_SDA  5

// Fuso horário de Brasília (UTC-3, sem horário de verão)
const long GMT_OFFSET_SEC = -3 * 3600;
const int  DST_OFFSET_SEC = 0;
const char* NTP_SERVER    = "pool.ntp.org";

const unsigned long INTERVALO_LEITURA_MS = 10000;     // 10 s
const unsigned long INTERVALO_NTP_MS     = 3600000UL; // 1 hora
const unsigned long INTERVALO_OLED_MS    = 1000;
const unsigned long INTERVALO_MQTT_MS    = 5000;

// ====================== OBJETOS ======================
DHT dht(DHT_PIN, DHT_TYPE);
RTC_DS3231 rtc;
bool rtcOk = false;

WiFiClient wifiClient;
PubSubClient mqtt(wifiClient);

// OLED 0.42" (72x40) por I2C por software, para não conflitar com o RTC
U8G2_SSD1306_72X40_ER_F_SW_I2C display(U8G2_R0, OLED_SCL, OLED_SDA, U8X8_PIN_NONE);

// ====================== VARIÁVEIS ======================
float temperatura = NAN;
float umidade     = NAN;
char  dataHora[25] = "--/--/---- --:--:--";

unsigned long ultimaLeitura       = 0;
unsigned long ultimoNTP           = 0;
unsigned long ultimoOLED          = 0;
unsigned long ultimaTentativaMQTT = 0;

// ====================== WI-FI ======================
void conectarWiFi() {
  if (WiFi.status() == WL_CONNECTED) return;
  Serial.print("Conectando ao Wi-Fi");
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  unsigned long inicio = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - inicio < 15000) {
    delay(500);
    Serial.print(".");
  }
  if (WiFi.status() == WL_CONNECTED) {
    Serial.print("\nWi-Fi conectado. IP: ");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("\nFalha ao conectar no Wi-Fi.");
  }
}

// ====================== NTP -> RTC ======================
void sincronizarNTP() {
  if (WiFi.status() != WL_CONNECTED) return;

  configTime(GMT_OFFSET_SEC, DST_OFFSET_SEC, NTP_SERVER);
  struct tm t;
  if (getLocalTime(&t, 10000)) {
    if (rtcOk) {
      rtc.adjust(DateTime(t.tm_year + 1900, t.tm_mon + 1, t.tm_mday,
                          t.tm_hour, t.tm_min, t.tm_sec));
    }
    Serial.println("Hora sincronizada via NTP e gravada no DS3231.");
  } else {
    Serial.println("Falha no NTP. Usando hora do DS3231.");
  }
  ultimoNTP = millis();
}

// ====================== MQTT ======================
// Chamada sempre que chega mensagem em um tópico assinado
void callbackMQTT(char* topic, byte* payload, unsigned int length) {
  String msg;
  for (unsigned int i = 0; i < length; i++) msg += (char)payload[i];

  Serial.print("Recebido em ");
  Serial.print(topic);
  Serial.print(": ");
  Serial.println(msg);
}

void reconectarMQTT() {
  if (mqtt.connected() || WiFi.status() != WL_CONNECTED) return;
  if (millis() - ultimaTentativaMQTT < INTERVALO_MQTT_MS) return;
  ultimaTentativaMQTT = millis();

  Serial.print("Conectando ao broker MQTT... ");
  if (mqtt.connect(MQTT_CLIENT_ID)) {
    Serial.println("conectado.");
    mqtt.subscribe(TOPIC_COMANDO);
    Serial.print("Assinado em: ");
    Serial.println(TOPIC_COMANDO);
  } else {
    Serial.print("falhou, rc=");
    Serial.println(mqtt.state());
  }
}

void publicar() {
  if (!mqtt.connected()) return;

  char topico[80];
  char valor[32];

  if (!isnan(temperatura)) {
    snprintf(topico, sizeof(topico), "%s/temperatura", TOPIC_BASE);
    snprintf(valor, sizeof(valor), "%.1f", temperatura);
    mqtt.publish(topico, valor);
  }

  if (!isnan(umidade)) {
    snprintf(topico, sizeof(topico), "%s/umidade", TOPIC_BASE);
    snprintf(valor, sizeof(valor), "%.1f", umidade);
    mqtt.publish(topico, valor);
  }

  snprintf(topico, sizeof(topico), "%s/datahora", TOPIC_BASE);
  mqtt.publish(topico, dataHora);

  // Mensagem única em JSON
  char json[160];
  snprintf(json, sizeof(json),
           "{\"temperatura\":%.1f,\"umidade\":%.1f,\"datahora\":\"%s\"}",
           isnan(temperatura) ? 0.0 : temperatura,
           isnan(umidade) ? 0.0 : umidade,
           dataHora);
  snprintf(topico, sizeof(topico), "%s/json", TOPIC_BASE);
  mqtt.publish(topico, json);

  Serial.println(json);
}

// ====================== SENSORES E HORA ======================
void lerSensores() {
  temperatura = dht.readTemperature();
  umidade     = dht.readHumidity();
  if (isnan(temperatura) || isnan(umidade)) {
    Serial.println("Falha na leitura do DHT11.");
  }
}

void atualizarHora() {
  if (!rtcOk) return;
  DateTime agora = rtc.now();
  snprintf(dataHora, sizeof(dataHora), "%02d/%02d/%04d %02d:%02d:%02d",
           agora.day(), agora.month(), agora.year(),
           agora.hour(), agora.minute(), agora.second());
}

// ====================== OLED ======================
void atualizarOLED() {
  char linha[16];
  display.clearBuffer();
  display.setFont(u8g2_font_6x10_tf);

  if (isnan(temperatura)) snprintf(linha, sizeof(linha), "T: --");
  else                    snprintf(linha, sizeof(linha), "T:%.1fC", temperatura);
  display.drawStr(0, 12, linha);

  if (isnan(umidade)) snprintf(linha, sizeof(linha), "H: --");
  else                snprintf(linha, sizeof(linha), "H:%.0f%%", umidade);
  display.drawStr(0, 24, linha);

  // Mostra só a hora (HH:MM:SS): últimos 8 caracteres de dataHora
  size_t len = strlen(dataHora);
  if (len >= 8) display.drawStr(0, 36, dataHora + len - 8);

  display.sendBuffer();
}

// ====================== SETUP ======================
void setup() {
  Serial.begin(115200);
  delay(500);

  // I2C do RTC (hardware)
  Wire.begin(RTC_SDA, RTC_SCL);
  rtcOk = rtc.begin();
  if (!rtcOk) Serial.println("DS3231 nao encontrado. Verifique as ligacoes.");

  display.begin();
  dht.begin();

  conectarWiFi();
  sincronizarNTP();

  mqtt.setServer(MQTT_BROKER, MQTT_PORT);
  mqtt.setCallback(callbackMQTT);
  reconectarMQTT();

  if (rtcOk) atualizarHora();
}

// ====================== LOOP ======================
void loop() {
  if (WiFi.status() != WL_CONNECTED) conectarWiFi();
  reconectarMQTT();
  mqtt.loop();   // processa mensagens recebidas e mantém a conexão

  if (WiFi.status() == WL_CONNECTED && millis() - ultimoNTP >= INTERVALO_NTP_MS) {
    sincronizarNTP();
  }

  if (millis() - ultimaLeitura >= INTERVALO_LEITURA_MS) {
    ultimaLeitura = millis();
    lerSensores();
    atualizarHora();
    publicar();
  }

  if (millis() - ultimoOLED >= INTERVALO_OLED_MS) {
    ultimoOLED = millis();
    atualizarHora();
    atualizarOLED();
  }
}
