
#include <LiquidCrystal.h>
#include <DHT.h>

// LCD configuration
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

// Temperature sensor
#define DHTPIN A0
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// Potentiometer
#define POTPIN A1

// Motor driver
#define ENA 9
#define IN1 8
#define IN2 7

// LED indicators
#define GREEN_LED 10
#define YELLOW_LED 13
#define RED_LED A2

// Active buzzer
#define BUZZER A3

// System variables
float temperature = 0;
float difference = 0;

int setpoint = 20;
int pwmValue = 0;
int fanPercent = 0;

bool sensorValid = false;

unsigned long lastSensorRead = 0;
unsigned long lastDisplayUpdate = 0;

void setup() {

  Serial.begin(9600);

  lcd.begin(16, 2);
  dht.begin();

  pinMode(POTPIN, INPUT);

  // Motor outputs
  pinMode(ENA, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);

  // LED outputs
  pinMode(GREEN_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);

  // Buzzer output
  pinMode(BUZZER, OUTPUT);

  // Set motor direction
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  // Start with all actuators OFF
  analogWrite(ENA, 0);

  digitalWrite(GREEN_LED, LOW);
  digitalWrite(YELLOW_LED, LOW);
  digitalWrite(RED_LED, LOW);
  digitalWrite(BUZZER, LOW);

  lcd.print("Temperature Fan");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
}

void loop() {

  unsigned long currentTime = millis();

  // Read potentiometer
  int potValue = analogRead(POTPIN);

  // Adjustable setpoint: 20 to 40 C
  setpoint = map(potValue, 0, 1023, 40, 10);

  // Read temperature every 2 seconds
  if (currentTime - lastSensorRead >= 2000) {

    lastSensorRead = currentTime;

    temperature = dht.readTemperature();

    sensorValid = !isnan(temperature);
  }

  // Sensor error protection
  if (!sensorValid) {

    analogWrite(ENA, 0);

    digitalWrite(GREEN_LED, LOW);
    digitalWrite(YELLOW_LED, LOW);
    digitalWrite(RED_LED, LOW);
    digitalWrite(BUZZER, LOW);

    if (currentTime - lastDisplayUpdate >= 500) {

      lastDisplayUpdate = currentTime;

      lcd.setCursor(0, 0);
      lcd.print("Waiting/Sensor  ");

      lcd.setCursor(0, 1);
      lcd.print("Fan: OFF        ");
    }

    return;
  }

  // Calculate temperature difference
  difference = temperature - setpoint;

  // Reset indicators before selecting state
  bool greenState = LOW;
  bool yellowState = LOW;
  bool redState = LOW;
  bool buzzerState = LOW;

  // STATE 1: Normal temperature
  if (difference < 0) {

    pwmValue = 0;
    greenState = HIGH;
  }

  // STATE 2: Warm temperature
  else if (difference < 5) {

    pwmValue = 128;
    yellowState = HIGH;
  }

  // STATE 3: High temperature
  else if (difference < 10) {

    pwmValue = 192;
    redState = HIGH;

    // Buzzer: 500 ms ON, 500 ms OFF
    buzzerState = (currentTime / 500) % 2 == 0;
  }

  // STATE 4: Very high temperature
  else {

    pwmValue = 255;

    // Flash red LED every 250 ms
    redState = (currentTime / 250) % 2 == 0;

    // Continuous alarm
    buzzerState = HIGH;
  }

  // Apply motor speed
  analogWrite(ENA, pwmValue);

  // Apply LED and buzzer states
  digitalWrite(GREEN_LED, greenState);
  digitalWrite(YELLOW_LED, yellowState);
  digitalWrite(RED_LED, redState);
  digitalWrite(BUZZER, buzzerState);

  // Convert PWM to percentage
  fanPercent = round(pwmValue * 100.0 / 255.0);

  // Update LCD every 500 ms
  if (currentTime - lastDisplayUpdate >= 500) {

    lastDisplayUpdate = currentTime;

    // Clear first line
    lcd.setCursor(0, 0);
    lcd.print("                ");

    // Display temperature and setpoint
    lcd.setCursor(0, 0);
    lcd.print("T:");
    lcd.print(temperature, 1);
    lcd.print(" S:");
    lcd.print(setpoint);
    lcd.print("C");

    // Clear second line
    lcd.setCursor(0, 1);
    lcd.print("                ");

    // Display fan status
    lcd.setCursor(0, 1);

    if (pwmValue == 0) {
      lcd.print("Fan: OFF");
    }
    else {
      lcd.print("Fan: ");
      lcd.print(fanPercent);
      lcd.print("%");
    }

    // Serial monitor information
    Serial.print("Temperature: ");
    Serial.print(temperature);

    Serial.print(" C | Setpoint: ");
    Serial.print(setpoint);

    Serial.print(" C | Difference: ");
    Serial.print(difference);

    Serial.print(" C | Fan PWM: ");
    Serial.print(fanPercent);
    Serial.println("%");
  }
}
