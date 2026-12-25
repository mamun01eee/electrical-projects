# FIG. 12: Motor Control & Panel Wiring

**Category:** Motor Control, Switchgear & Protection  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Motor Control & Panel Wiring diagram](diagram.svg)

## Overview

The core of my hands-on work: starter circuits, contactors and overload protection wired into panels, checked for continuity, and tested before power-up.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| MCCB | ON · THERMAL + MAGNETIC | Main protection and isolation for the starter: trips on overload and short-circuit. |
| Contactor | COIL ON = POLES CLOSED | Main poles carry motor current when the coil is energised; auxiliary contacts seal in and indicate. |
| Overload | 95-96 NC · SET TO FLC | Thermal overload relay set to motor full-load current; its NC contact drops the coil on trip. |
| Motor | 3-PHASE LOAD | Runs when the contactor closes; rotation and current checked on the first supervised run. |

## Sequence and checks

- **Power circuit:** MCCB → contactor → overload relay → motor, in series, sized and terminated for the load, phase sequence checked before the first start.
- **Control circuit:** start/stop push buttons with contactor self-holding (seal-in), overload trip contact in series, indication lamps for run / trip states.
- **Panel build:** DIN-rail layout, numbered ferrules, separated power and control wiring, terminal schedule.
- **Before power-up:** continuity and insulation checks, control-circuit dry test, supervised first run watching current and rotation.

**Tags:** Motor starters, Contactors, Overload protection, Panel wiring

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
