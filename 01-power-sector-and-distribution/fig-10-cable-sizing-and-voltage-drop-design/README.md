# FIG. 10: Cable Sizing & Voltage Drop Design

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Cable Sizing & Voltage Drop Design diagram](diagram.svg)

## Overview

Choosing a cable is a calculation, not a guess: load current, installation method, correction factors and voltage drop decide the size before anything is pulled.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Load Current | STEP 1 · LOAD | Design current from load power, power factor and supply voltage. |
| Protective Device | STEP 2 · PROTECTION | Device rating above design current, below cable capacity: the cable is protected, not just the load. |
| Cable Capacity | STEP 3 · DERATING | Table capacity corrected for installation method, grouping and ambient temperature. |
| Voltage Drop | STEP 4 · DROP | Drop checked over the actual route length and kept within limits so motors start and lights stay bright. |
| Selected Cable | RESULT | Final size, type and route recorded; terminations and glands matched to the cable. |

## Sequence and checks

- **Rule:** design current ≤ device rating ≤ cable capacity, always in that order.
- **Long runs:** voltage drop, not heating, often decides the size.
- **Record:** calculation kept with the panel schedule for future load additions.

**Tags:** Cable sizing, Voltage drop, Design

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
