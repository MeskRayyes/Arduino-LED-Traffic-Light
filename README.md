
# Arduino LED Traffic Light System

## Project Overview

An Arduino-based traffic light simulation using
three LEDs to demonstrate how programming instructions
control electronic components.

## Technologies

- Arduino Uno
- Arduino C++
- Digital input/output
- Electronic circuits

## Hardware Components

| Component | Quantity |
|---|---:|
| Arduino Uno | 1 |
| Red LED | 1 |
| Yellow LED | 1 |
| Green LED | 1 |
| 220 Ohm Resistor | 3 |
| Breadboard | 1 |
| Jumper wires | As required |

## Circuit Connections

| LED | Arduino Pin |
|---|---|
| Red | D8 |
| Yellow | D9 |
| Green | D10 |

Each LED is connected in series with a
220-ohm current-limiting resistor.

## How It Works

1. The red LED turns on to represent STOP.
2. The green LED turns on to represent GO.
3. The yellow LED turns on to represent PREPARE TO STOP.
4. The sequence repeats automatically.

## Programming Concepts

- Variables and constants
- pinMode()
- digitalWrite()
- delay()
- Sequential execution
- Repeating instructions
- Basic logic

## Educational Applications

This project can help beginners understand:

- How Arduino works
- Electronic components and circuits
- Programming instructions
- Timing and sequencing
- How code controls physical devices

## Source Code

See `TrafficLight.ino`.

## Future Improvements

- Add a pedestrian crossing button.
- Add a pedestrian LED signal.
- Introduce countdown timers.
- Implement non-blocking timing using millis().
