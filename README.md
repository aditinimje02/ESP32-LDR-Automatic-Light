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

## Level 2: Non-Blocking Programming

### Objective
To implement non-blocking timing using millis() in ESP32.

### Working
The ESP32 reads the LDR sensor every 500 milliseconds and updates the LED according to light intensity. It prints the sensor value and LED status every 2000 milliseconds.

### Timer Used
The millis() function is used to manage two independent time intervals.

### Why Non-Blocking?
The delay() function stops the execution of the loop temporarily. Using millis() allows multiple tasks to run at different time intervals without blocking the main loop.

### Result
Successfully implemented non-blocking sensor reading and LED control using ESP32.
