# Strain gauge torque measurement
#  Arduino-Based Torque Monitoring System

##  Project Overview
This project is a **Torque Monitoring System** that measures force using a Force Sensitive Resistor (FSR) and calculates torque using an Arduino Uno.

The system displays real-time torque values on an LCD screen, making it useful for mechanical and industrial applications.

---

##  Objective
- To measure applied force using an FSR sensor
- To calculate torque using the formula: Torque = Force × Radius
- To display real-time torque values on an LCD
- To provide a low-cost monitoring system

---

##  Components Used
- Arduino UNO  
- Force Sensitive Resistor (FSR)  
- 16x2 LCD Display (I2C)  
- Breadboard  
- Resistor  
- Jumper Wires  

---

##  Working Principle
1. FSR detects applied force and sends analog signal to Arduino  
2. Arduino reads analog values from the sensor  
3. Force is calculated from sensor data  
4. Torque is calculated using:  
   **Torque = Force × Radius**  
5. Result is displayed on LCD screen  

---

##  Formula Used
Torque (T) = Force (F) × Radius (r)

Where:
- Force (F) is measured from sensor  
- Radius (r) is predefined (0.05 m)

---

##  Arduino Code
```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

#define FSR_PIN A0
float shaft_radius = 0.05;

void setup() {
    Serial.begin(9600);
    lcd.init();
    lcd.backlight();
    lcd.setCursor(0, 0);
    lcd.print("Torque Monitor");
}

void loop() {
    int sensorValue = analogRead(FSR_PIN);
    float force = sensorValue * 0.1;
    float torque = force * shaft_radius;

    lcd.setCursor(0, 1);
    lcd.print("T: ");
    lcd.print(torque);
    lcd.print(" Nm    ");

    delay(500);
}


Simulation Link:
https://www.tinkercad.com/things/1x85gpPKj34-strain-gauge-tourque-management?sharecode=crhuMAJbus7H2ZbJ1M0-EAecPdxCFfG4meuaDZdoNtA
