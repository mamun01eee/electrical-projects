# FIG. 14: DOL Motor Starter

**Category:** Motor Control, Switchgear & Protection  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![DOL Motor Starter diagram](diagram.svg)

## Overview

Direct-on-line starting: full voltage to the motor through one contactor, with the real control ladder below: control fuse, STOP normally-closed, START normally-open with seal-in auxiliary in parallel, overload normally-closed, then the coil to neutral.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Supply | 3-PHASE | Power circuit supply through the MCCB. |
| MCCB | SHORT-CIRCUIT | Protects the starter and cable against short-circuit. |
| Contactor KM | MAIN + AUX CONTACTS | Main contacts carry motor current; the auxiliary contact seals the coil in. |
| Overload Relay | SET TO FLC | Dial set to motor full-load current; its NC contact drops the coil on trip. |
| Motor | U · V · W | Runs when KM closes; run lamp steady, trip lamp blinks only on trip. |
| Control Ladder | L → FUSE → STOP → START → OL → COIL → N | Every control wire ends on a terminal; seal-in aux is in parallel with START only. |

## Sequence and checks

- **Press START:** coil energises, main contacts close, aux contact seals in after the button is released.
- **Press STOP or trip:** STOP NC, overload NC, or supply loss all break the coil circuit.
- **Set the overload:** to nameplate full-load current; check rotation and current on first run.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
