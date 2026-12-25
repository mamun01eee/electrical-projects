# FIG. 29: Drone Build

**Category:** Automation & Builds  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Drone Build diagram](diagram.svg)

## Overview

A quadcopter assembled and wired by hand: frame, brushless motors and ESCs, flight controller, receiver and power distribution: then configured and checked before flight.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Battery | LIPO · XT60 | LiPo battery through an XT60 connector feeds the whole quadcopter. |
| Power Dist. + Flight Ctrl | PDB POWER · FC SIGNAL | Power distribution board feeds the ESCs; the flight controller sends the control signals. |
| Receiver | UART | Receiver link to the flight controller, with failsafe verified before flight. |
| ESC | MOTOR DRIVES | Electronic speed controllers drive the brushless motors; calibration and direction checked on the bench, propellers off. |
| 4× BLDC + Prop | 4× BLDC + PROP | Four brushless motors with propellers: rotation, vibration and battery voltage checked pre-flight. |

## Sequence and checks

- **Power distribution:** battery → power distribution board → ESCs → brushless motors, wire gauge matched to current.
- **Assembly:** frame, flight controller, receiver and motors wired and mounted by hand.
- **Configuration:** ESC calibration, motor direction and flight-controller setup checked on the bench, propellers off.
- **Pre-flight check:** rotation, vibration, battery voltage and failsafe verified.

**Tags:** Brushless motors, ESC, Flight controller

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
