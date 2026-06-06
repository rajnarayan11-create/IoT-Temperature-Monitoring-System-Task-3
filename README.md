# IoT Temperature Monitoring System

This project is a virtual IoT simulation of a Temperature Monitoring System built using Arduino Uno, an LM35 Temperature Sensor, and a 16x2 I2C LCD Display. It reads analog temperature data and displays it dynamically in Celsius.

## Features
- Real-time temperature tracking using LM35.
- Interfaced via I2C protocol to reduce wiring complexity for the 16x2 LCD display.
- Accurate analog-to-digital signal conversion and calibration.

## Components Used
- Arduino Uno
- LM35 Temperature Sensor
- 16x2 LCD Display (with I2C Module)
- Breadboard & Connecting Wires

## Circuit Simulation
Yahan aap apni uploaded photo ka link lagayein:
![Simulation Screenshot](PASTE_YOUR_IMAGE_URL_HERE)

## Video Demonstration
Yahan aap apni uploaded video ka link ya drive link lagayein:
https://github.com/user-attachments/assets/a3908e92-9e68-46a4-be64-5a9a6044a437
## Source Code

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// Initialize the LCD with I2C address 0x27, 16 columns, and 2 rows
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  lcd.init();         // Initialize LCD
  lcd.backlight();    // Turn on the backlight
}

void loop() {
  int value = analogRead(A0);                 // Read raw analog data from LM35
  float voltage = value * (5.0 / 1023.0);     // Convert into voltage
  float temp = voltage * 100.0;               // Convert voltage to Celsius
  
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Temp");                          // Display label
  
  lcd.setCursor(0, 1);
  lcd.print(temp);                            // Display temperature value
  lcd.print(" C");
  
  delay(1000);                                // Update interval
}
