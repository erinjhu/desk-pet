## Overview

A desk bot that gets startled when you get too close

## Hardware 

* **STM32F401RE:** Runs FreeRTOS and coordinates distance sampling and servo movement.
* **HC-SR04 Ultrasonic Sensor:** Measures distance in front of the bot by sending a trigger pulse and timing how long the echo pulse takes to return.
* **MG90S Servo:** Moves the frog back/hiding position when an object gets within range, using a 50 Hz PWM signal (typically ~1 ms to 2 ms pulse width).
* **5V Power + Voltage Divider + Common Ground:** 5V powers the `MG90S` and `HC-SR04`, and 3.3V goes to the STM32 pin.


## Tasks

| Task | Role | Input / Output |
| --- | --- | --- |
| `SensorTask` | Periodically triggers the `HC-SR04` (ultrasonic sensor), computes distance (cm), and filters out noisy spikes. | Sends filtered distance readings to `xDistanceQueue`. |
| `ControlTask` | Evaluates the distance state machine and decides whether the frog should stay forward or move back. | Reads `xDistanceQueue`; sends target servo position to `xServoQueue`. |
| `ServoTask` | Updates the hardware timer PWM pulse width to move the `MG90S` smoothly to the target angle. | Reads `xServoQueue`; drives `MG90S` PWM output. |

## State Machine

| State | Behavior | Transition Condition |
| --- | --- | --- |
| `FORWARD` | Frog sits in its normal resting/forward position. | Distance drops below close threshold (e.g., `< 20 cm`) $\rightarrow$ `BACK` |
| `BACK` | Frog moves back / tucks away from the close object. | Distance stays safely clear (e.g., `> 30 cm`) for a short settle/cooldown window $\rightarrow$ `FORWARD` |