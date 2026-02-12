#include <EEPROM.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

/* LCD configuration */
LiquidCrystal_I2C lcd(0x27, 16, 2);

/* Variable declaration */
long duration, inches;
int set_val, percentage;
bool state = 0, pump = 0;

/* Pin definition */
#define TRIG_PIN 2
#define ECHO_PIN 3
#define BUTTON_PIN 10
#define MODE_PIN 11
#define RELAY_PIN 13

/* Function prototype */
long microsecondsToInches(long microseconds);

void setup() {
  lcd.begin();
  lcd.print("WATER LEVEL:");
  lcd.setCursor(0, 1);
  lcd.print("PUMP:OFF MANUAL");

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(MODE_PIN, INPUT_PULLUP);
  pinMode(RELAY_PIN, OUTPUT);

  /* Read stored tank height */
  set_val = EEPROM.read(0);
  if (set_val > 20) set_val = 20;
}

void loop() {

  /* Ultrasonic trigger */
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH);
  inches = microsecondsToInches(duration);

  /* Calculate water level percentage */
  percentage = (set_val - inches) * 110 / set_val;
  if (percentage < 0) percentage = 0;

  /* Display percentage */
  lcd.setCursor(12, 0);
  lcd.print(percentage);
  lcd.print("% ");

  /* AUTO mode pump control */
  if (percentage < 30 && digitalRead(MODE_PIN))
    pump = 1;

  if (percentage > 85)
    pump = 0;

  /* Relay output */
  digitalWrite(RELAY_PIN, !pump);

  /* Display pump status */
  lcd.setCursor(5, 1);
  if (pump)
    lcd.print("ON ");
  else
    lcd.print("OFF");

  /* Display mode */
  lcd.setCursor(9, 1);
  if (!digitalRead(MODE_PIN))
    lcd.print("MANUAL");
  else
    lcd.print("AUTO  ");

  /* Button operation */
  if (!digitalRead(BUTTON_PIN) && !state && digitalRead(MODE_PIN)) {
    state = 1;
    set_val = inches;
    EEPROM.write(0, set_val);
  }

  if (!digitalRead(BUTTON_PIN) && !state && !digitalRead(MODE_PIN)) {
    state = 1;
    pump = !pump;
  }

  if (digitalRead(BUTTON_PIN))
    state = 0;

  delay(500);
}

/* Convert echo time to inches */
long microsecondsToInches(long microseconds) {
  return microseconds / 29 / 2;
}
