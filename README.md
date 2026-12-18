# Arduino-Based Parking Distance Indicator System

## Project Overview

The Arduino-Based Parking Distance Indicator System is a parking assistance prototype designed to help drivers identify the distance between a vehicle and an obstacle.

This system uses an ultrasonic sensor to measure the distance, an Arduino board to process the data, a 7-segment display to indicate the distance range, and an LED to provide a warning when an obstacle is within 1 meter.

## Objectives

- To measure the distance between a vehicle and an obstacle.
- To indicate the distance using a 7-segment display.
- To provide an LED warning when an obstacle is within 1 meter.
- To develop a simple and low-cost parking assistance prototype.

## Components Used

- Arduino Board
- Ultrasonic Sensor (HC-SR04)
- 7-Segment Display (Common Cathode)
- LED

## Working Principle

1. The ultrasonic sensor measures the distance between the vehicle and an obstacle.
2. The Arduino receives and processes the distance data.
3. If the measured distance is below 100 cm, the 7-segment display turns OFF and the LED blinks.
4. If the measured distance is 100 cm or above, the 7-segment display shows the hundreds digit of the measured distance.
5. The system provides a simple visual indication to assist during vehicle parking.

## Technologies Used

- Arduino
- Embedded C/C++
- Ultrasonic Sensing

## Applications

- Vehicle parking assistance.
- Parking distance indication.
- Obstacle distance monitoring.

## Project Type

Academic Embedded Systems Project
