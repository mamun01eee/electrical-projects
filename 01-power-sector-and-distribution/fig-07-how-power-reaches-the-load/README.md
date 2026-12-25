# FIG. 07: How Power Reaches the Load

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![How Power Reaches the Load diagram](diagram.svg)

## Overview

The last journey of electricity inside a building: service line and meter, main switch and distribution board, protective devices, then final circuits to the load: with earthing bonded throughout.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Service Line | INCOMER | Utility service line brings the supply to the premises at 400 V three-phase or 230 V single-phase. |
| Energy Meter | METERING | The meter records consumption; it is sealed by the utility and never bypassed. |
| Main Switch | MAIN ISOLATION | One switch isolates the whole installation for safe maintenance. |
| Distribution Board | DISTRIBUTION | The board splits the supply into final circuits, each protected by its own MCB, with RCCB earth-leakage protection. |
| Final Circuits | FINAL CIRCUITS | Radial final circuits feed lights, fans and sockets, cable sized to the protective device. |
| Load | LOAD | Loads run phase-to-neutral at 230 V; neutral and earth stay separate after the board. |

## Sequence and checks

- **Protection order:** main switch, then board devices, then final-circuit MCBs: a fault trips the nearest device first.
- **Earthing:** earth bar in the board bonded to the earth electrode; every socket earth pin continuous back to it.
- **Testing:** polarity, insulation resistance and earth continuity checked before energising.

**Tags:** Service connection, Distribution board, Earthing

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
