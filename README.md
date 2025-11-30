# Codigo Proyecto final Programación aplicada
Link para la descargar de un codigo en Arduino IDE
//GRUPO 6 - EXAMEN FINAL
//-Ferrer Mucha Brigitte Leidy
//-SANTANA COLLACHAGUA Johan
//-TORRES LEON Diego Ricardo
//-MENDEZ HUAMAN Erick Kenyi

/* CONFIGURACIÓN BLYNK */
#define BLYNK_TEMPLATE_ID "TMPL2XO8UloEX"
#define BLYNK_TEMPLATE_NAME "PROYECTO DIEGO"
#define BLYNK_AUTH_TOKEN "bdSVMORkFOv-isfo9fHuOGjszyzI6rrE"

#include <WiFi.h>
#include <WiFiClient.h>
#include <BlynkSimpleEsp32.h>
#include <LiquidCrystal_I2C.h>
#include <DHT.h>
#include <Wire.h>
#include <ThingSpeak.h>

/* CONFIGURACIÓN WIFI */
char ssid[] = "Redmi10";
char pass[] = "87654321";

/* CONFIGURACIÓN DHT11 */
#define DHTPIN 14
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

/* CONFIGURACIÓN LCD */
#define SDA_PIN 32
#define SCL_PIN 33
LiquidCrystal_I2C lcd(0x27, 16, 2);

/* CONFIGURACIÓN THINGSPEAK */
WiFiClient client;
unsigned long channelID = 3185171;
const char * writeAPIKey = "6C5ON2D4MUHRUK49";

unsigned long lastTS = 0;
const long TS_INTERVAL = 1800000; // 30 minutos

/* VARIABLES */
float temperatura = 0;
float humedad = 0;

// RECONEXIÓN AUTOMÁTICA
void checkConnections() {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Reconectando WiFi...");
    WiFi.begin(ssid, pass);
  }
  if (!Blynk.connected()) {
    Serial.println("Reconectando Blynk...");
    Blynk.connect();
  }
}

void setup() {
  Serial.begin(115200);

  Wire.begin(SDA_PIN, SCL_PIN);
  lcd.init();
  lcd.backlight();
  lcd.print("Iniciando...");
  delay(1000);

  dht.begin();
  WiFi.begin(ssid, pass);
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
  ThingSpeak.begin(client);

  lcd.clear();
  lcd.setCursor(0, 0); lcd.print("Sistema Listo");
  lcd.setCursor(0, 1); lcd.print("ESP32 DHT11");
  delay(1000);
}

void loop() {
  Blynk.run();
  checkConnections();

  static unsigned long lastRead = 0;
  if (millis() - lastRead >= 2000) { // Lectura cada 2s
    lastRead = millis();

    float h = dht.readHumidity();
    float t = dht.readTemperature();

    if (!isnan(h) && !isnan(t)) {
      humedad = h;
      temperatura = t;

      // BLYNK
      Blynk.virtualWrite(V0, humedad);
      Blynk.virtualWrite(V1, temperatura);

      // SERIAL
      Serial.print("Hum: ");
      Serial.print(humedad);
      Serial.print("% | Temp: ");
      Serial.println(temperatura);

      // LCD
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Temp: ");
      lcd.print(temperatura);
      lcd.print(" C");
      lcd.setCursor(0, 1);
      lcd.print("Hum: ");
      lcd.print(humedad);
      lcd.print(" %");
    }
  }

  /* THINGSPEAK CADA 30 MIN */
  if (millis() - lastTS >= TS_INTERVAL) {
    lastTS = millis();

    ThingSpeak.setField(1, temperatura);
    ThingSpeak.setField(2, humedad);

    int status = ThingSpeak.writeFields(channelID, writeAPIKey);

    if (status == 200) Serial.println("✔ Datos enviados a ThingSpeak");
    else Serial.println("✖ Error TS: " + String(status));
  }
}
