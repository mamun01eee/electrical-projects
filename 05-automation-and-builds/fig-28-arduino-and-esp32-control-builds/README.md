# FIG. 28: Arduino & ESP32 Control Builds

**Category:** Automation & Builds  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Arduino & ESP32 Control Builds diagram](diagram.svg)

## Overview

Microcontroller projects that sense, decide and switch: one sensor input, controller logic, then a relay contact switching the motor supply, with a flyback diode across the inductive load.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Sensor | ONE INPUT | Sensor input to the controller: the sense step of sense, decide, switch. |
| Arduino / ESP32 | DECIDE | Controller logic decides from the sensor input and drives the output through a driver stage. |
| Relay | COIL ON → NO CLOSES | Relay contact switches the separate load supply; contact rating checked for the load. |
| Motor | SWITCHED LOAD | Inductive load switched by the relay, with a flyback diode across it for protection. |

## Sequence and checks

- **Sense → decide → switch:** sensor input, controller logic, relay output: the same pattern as industrial control, at bench scale.
- **Electrical side first:** relay contact rating, flyback protection, clean fused low-voltage supply.
- **From diagram to prototype:** wiring diagram, code, bench test, working build.
- **Supporting skill:** sharpens testing and fault-finding instincts used in panel work.

**Tags:** Arduino, ESP32, Sensors, Relays

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
