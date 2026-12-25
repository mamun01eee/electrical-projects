# FIG. 08: Three-Phase Distribution Board with MCB/RCCB

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Three-Phase Distribution Board with MCB/RCCB diagram](diagram.svg)

## Overview

A three-phase board built and wired by hand: incomer MCCB, busbar chamber, RCCB groups and MCB final circuits, loads balanced across L1, L2 and L3.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Incomer MCCB | INCOMER | Main MCCB protects the board and cable against overload and short-circuit. |
| Busbar Chamber | BUSBARS | Copper busbars distribute the three phases; neutral and earth bars kept separate and labelled. |
| RCCB Groups | EARTH LEAKAGE | RCCBs trip on 30 mA leakage to protect people; circuits grouped so one trip does not kill the whole board. |
| MCB Circuits | FINAL CIRCUITS | Each final circuit has its own MCB rated to its cable size and load. |
| Balanced Loads | LOAD BALANCE | Single-phase loads spread evenly across phases so neutral current stays low. |

## Sequence and checks

- **Load schedule:** every way labelled with circuit, cable size and MCB rating.
- **Balance check:** clamp-meter each phase under load; move circuits until phases are close.
- **RCCB test:** test button and trip-time checked at commissioning.

**Tags:** Distribution board, MCB / RCCB, Load balancing

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
