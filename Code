#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <DHT.h>

const char* ssid = "YOUR SSID";     // ssid it the network name btw
const char* password = "YOUR PASSWORD";

// PIN
const int PIN_SDA = 21;
const int PIN_SCL = 22;
const int PIN_DHT = 4;
const int PIN_TOUCH = 15;
const int PIN_RELAY = 2;

#define DHTTYPE DHT22
#define SCREEN_W 128
#define SCREEN_H 64

// Most of these blue 5V relay boards are active-low
const bool RELAY_ACTIVE_LOW = true;

enum RunMode { AUTO_MODE, FORCE_ON, FORCE_OFF };
RunMode mode = AUTO_MODE;

float targetTemp = 26.0;
bool relayOn = false;

float tempC = NAN;
float humidity = NAN;

unsigned long lastDhtRead = 0;
unsigned long lastTouchMs = 0;
int prevTouch = LOW;

Adafruit_SSD1306 oled(SCREEN_W, SCREEN_H, &Wire, -1);
DHT dht(PIN_DHT, DHTTYPE);
WebServer web(80);

void setRelay(bool state) {
  relayOn = state;
  if (RELAY_ACTIVE_LOW) {
    digitalWrite(PIN_RELAY, state ? LOW : HIGH);
  } else {
    digitalWrite(PIN_RELAY, state ? HIGH : LOW);
  }
}

void drawScreen() {
  oled.clearDisplay();
  oled.setTextColor(SSD1306_WHITE);

  // Top status bar
  oled.setTextSize(1);
  oled.setCursor(0, 0);
  if (mode == AUTO_MODE) oled.print("AUTO");
  else if (mode == FORCE_ON) oled.print("ON");
  else oled.print("OFF");

  oled.setCursor(78, 0);
  oled.print(relayOn ? "RELAY:ON" : "RELAY:OFF");

  // Temperature & humidity
  oled.setTextSize(2);
  oled.setCursor(0, 18);
  if (isnan(tempC)) oled.print("--.- C");
  else {
    oled.print(tempC, 1);
    oled.print(" C");
  }

  oled.setCursor(0, 42);
  if (isnan(humidity)) oled.print("--.- %");
  else {
    oled.print(humidity, 1);
    oled.print(" %");
  }

  oled.setTextSize(1);
  oled.setCursor(82, 48);
  oled.print("T:");
  oled.print(targetTemp, 1);

  oled.display();
}

const char* wifiStatusName(wl_status_t st) {
  switch (st) {
    case WL_IDLE_STATUS:     return "WL_IDLE_STATUS (0)";
    case WL_NO_SSID_AVAIL:   return "WL_NO_SSID_AVAIL (1)";
    case WL_SCAN_COMPLETED:  return "WL_SCAN_COMPLETED (2)";
    case WL_CONNECTED:       return "WL_CONNECTED (3)";
    case WL_CONNECT_FAILED:  return "WL_CONNECT_FAILED (4)";
    case WL_CONNECTION_LOST: return "WL_CONNECTION_LOST (5)";
    case WL_DISCONNECTED:    return "WL_DISCONNECTED (6)";
    default:                 return "UNKNOWN_STATUS";
  }
}

void connectWifi() {
  Serial.print("Connecting to \"");
  Serial.print(ssid);
  Serial.println("\"...");

  WiFi.disconnect(true);
  delay(100);
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);
  WiFi.setAutoReconnect(true);
  WiFi.begin(ssid, password);

  unsigned long start = millis();
  unsigned long lastDot = 0;

  while (WiFi.status() != WL_CONNECTED && (millis() - start < 20000)) {
    if (millis() - lastDot >= 500) {
      lastDot = millis();
      Serial.print(".");
    }
    delay(50);
  }
  Serial.println();

  if (WiFi.status() == WL_CONNECTED) {
    Serial.print("CONNECTED! IP: ");
    Serial.print(WiFi.localIP());
    Serial.print(" | RSSI: ");
    Serial.print(WiFi.RSSI());
    Serial.println(" dBm");
  } else {
    Serial.print("Wi-Fi failed after 20s. Status: ");
    Serial.println(wifiStatusName(WiFi.status()));
    Serial.println("Running offline for now.");
  }
}

String makePage() {
  String tStr = isnan(tempC) ? "--" : String(tempC, 1) + " &deg;C";
  String hStr = isnan(humidity) ? "--" : String(humidity, 1) + "%";
  String mStr = (mode == AUTO_MODE) ? "AUTO" : (mode == FORCE_ON ? "ON" : "OFF");

  String page = "<!DOCTYPE html><html><head><meta name='viewport' content='width=device-width,initial-scale=1'>";
  page += "<style>body{font-family:sans-serif;background:#121212;color:#f0f0f0;margin:20px;max-width:400px}";
  page += ".box{background:#1e1e1e;padding:14px;border-radius:8px;margin-bottom:12px}";
  page += "button,input{padding:8px 12px;border-radius:6px;border:0;margin-top:6px}";
  page += "button{background:#3b82f6;color:#fff}</style></head><body>";

  page += "<h3>Room Climate</h3><div class='box'>";
  page += "Temp: <b>" + tStr + "</b><br>";
  page += "Humidity: <b>" + hStr + "</b><br>";
  page += "Mode: <b>" + mStr + "</b> | Relay: <b>" + (relayOn ? "ON" : "OFF") + "</b><br>";
  page += "Threshold: <b>" + String(targetTemp, 1) + " &deg;C</b>";
  page += "</div>";

  page += "<div class='box'>Mode<br>";
  page += "<a href='/mode?v=auto'><button>Auto</button></a> ";
  page += "<a href='/mode?v=on'><button>On</button></a> ";
  page += "<a href='/mode?v=off'><button>Off</button></a></div>";

  page += "<div class='box'><form action='/thresh' method='get'>";
  page += "Set temp (&deg;C): <input type='number' step='0.5' name='val' value='" + String(targetTemp, 1) + "'>";
  page += "<button type='submit'>Update</button></form></div>";

  page += "</body></html>";
  return page;
}

void onRoot() {
  web.send(200, "text/html", makePage());
}

void onMode() {
  String v = web.arg("v");
  if (v == "auto") mode = AUTO_MODE;
  else if (v == "on") mode = FORCE_ON;
  else if (v == "off") mode = FORCE_OFF;

  drawScreen();
  web.sendHeader("Location", "/");
  web.send(303);
}

void onThresh() {
  if (web.hasArg("val")) {
    targetTemp = web.arg("val").toFloat();
    drawScreen();
  }
  web.sendHeader("Location", "/");
  web.send(303);
}

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("\n=== Standard ESP32 Climate Boot ===");

  pinMode(PIN_TOUCH, INPUT);
  pinMode(PIN_RELAY, OUTPUT);
  setRelay(false);

  Wire.begin(PIN_SDA, PIN_SCL);
  if (!oled.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("No OLED found at 0x3C");
  }
  oled.clearDisplay();
  oled.display();

  dht.begin();
  connectWifi();

  web.on("/", onRoot);
  web.on("/mode", onMode);
  web.on("/thresh", onThresh);
  web.begin();

  drawScreen();
}

void loop() {
  web.handleClient();

  // Cycle mode on touch with basic debounce
  int touchNow = digitalRead(PIN_TOUCH);
  if (touchNow == HIGH && prevTouch == LOW && millis() - lastTouchMs > 300) {
    lastTouchMs = millis();
    if (mode == AUTO_MODE) mode = FORCE_ON;
    else if (mode == FORCE_ON) mode = FORCE_OFF;
    else mode = AUTO_MODE;
    Serial.print("Mode -> ");
    Serial.println(mode == AUTO_MODE ? "AUTO" : (mode == FORCE_ON ? "ON" : "OFF"));
    drawScreen();
  }
  prevTouch = touchNow;

  // Poll DHT22 every 2.5s
  if (millis() - lastDhtRead >= 2500) {
    lastDhtRead = millis();

    float h = dht.readHumidity();
    float t = dht.readTemperature();
    if (!isnan(h) && !isnan(t)) {
      humidity = h;
      tempC = t;
    }

    if (mode == FORCE_ON) {
      setRelay(true);
    } else if (mode == FORCE_OFF) {
      setRelay(false);
    } else if (!isnan(tempC)) {
      if (tempC >= targetTemp) setRelay(true);
      else if (tempC <= targetTemp - 0.5) setRelay(false);
    }

    drawScreen();
  }
}
