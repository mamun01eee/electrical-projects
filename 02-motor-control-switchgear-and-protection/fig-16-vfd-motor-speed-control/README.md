# FIG. 16: VFD Motor Speed Control

**Category:** Motor Control, Switchgear & Protection  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![VFD Motor Speed Control diagram](diagram.svg)

## Overview

Variable speed without wasting energy: MCCB and line choke feed the drive, the VFD varies frequency and voltage to the motor, controlled from push buttons and a speed reference.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| MCCB | INCOMER | MCCB sized to drive input current protects the feeder cable. |
| Line Choke | INPUT FILTER | Input choke reduces harmonics and protects the drive rectifier from supply transients. |
| VFD Drive | SPEED CONTROL | The drive rectifies AC to DC, then inverts it back at variable frequency: motor speed follows frequency. |
| Motor | DRIVEN LOAD | Motor runs from soft start to full speed; cooling checked at sustained low speed. |
| Control Station | OPERATOR CONTROL | Start/stop push buttons and speed potentiometer wired to drive terminals; fault relay drives a trip lamp. |

## Sequence and checks

- **Parameters:** motor nameplate voltage, current, frequency and ramp times set before first run.
- **Protection:** drive electronic overload set to motor FLC; no contactor between drive and motor switched under load.
- **Energy:** fan and pump loads save heavily at reduced speed.

**Tags:** VFD, Motor control, Energy saving

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
