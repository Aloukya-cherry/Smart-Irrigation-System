# Smart-Irrigation-System
 Automated irrigation system using Arduino and Soil Moisture Sensor
# Smart Irrigation System

## Description
Automated irrigation system using soil moisture sensors and Arduino. 
When soil is dry, the water pump turns ON automatically. When soil is wet, pump turns OFF.

## Components Used
- Arduino Uno
- Soil Moisture Sensor
- 5V Relay Module
- DC Water Pump 12V
- LCD 16x2 with I2C

## Working Principle
1. Soil Moisture Sensor reads the moisture level.
2. Arduino converts it to percentage.
3. If moisture < 40%, Relay ON → Pump ON
4. If moisture > 60%, Relay OFF → Pump OFF

## Circuit Diagram
![Circuit](Circuit_Diagram.jpg)

## How to Use
1. Connect all components as per circuit.
2. Upload `Smart_Irrigation.ino` to Arduino.
3. Calibrate dryValue and wetValue in code.

## Learning Outcome
Sensor integration and automation concepts.

## Real-World Application
Smart Agriculture and Gardening

