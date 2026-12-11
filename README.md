# ESP32 Based Automatic Light Control Using LDR

## Introduction
This project uses an LDR (Light Dependent Resistor) sensor to detect surrounding light intensity and control an LED using ESP32.

## Components Used
- ESP32
- LDR Sensor
- LED
- 220 Ohm Resistor

## Working Principle
The LDR sensor measures light intensity and sends analog readings to ESP32.

- In dark conditions, the LED turns ON.
- In bright conditions, the LED turns OFF.

## Code Details
The ESP32 reads the sensor every 1 second using analogRead(). The LED responds according to a predefined threshold.

## How to Run
1. Open the project in Wokwi.
2. Start the simulation.
3. Change the LDR light intensity.
4. Observe the LED response in the simulation.

## Result
Successfully simulated an automatic light control system using ESP32 and an LDR sensor.
