# FIG. 05: Distribution Board & Load Management

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Distribution Board & Load Management diagram](diagram.svg)

## Overview

A distribution board is load management in a box: essential and general branches in parallel, each through its own RCCB and feeder MCBs, neutral through the RCCB to the neutral bar, and backup feeding the essential branch only through a changeover.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Main Incomer | MCCB | Sized for total load and cable, with clear isolation for the whole board. |
| Busbar | SINGLE-LINE | One bar drawn for the three phases; feeders are allocated R/Y/B to balance load. |
| Essential Loads | BACKUP CARRIED | Lights, fans and IT: fed through changeover so backup carries them on outage. |
| General Loads | GRID ONLY | Heavy non-essential loads drop when the grid fails. |
| RCCB | 30 mA · NEUTRAL THROUGH IT | Phase and neutral both pass through the RCCB so residual current is detected. |
| Neutral & Earth Bars | SEPARATE BARS | Neutral bar for circuit neutrals, earth bar for protective conductors: never mixed in the board. |

## Sequence and checks

- **Incomer:** main MCCB sized for the total load and cable.
- **Parallel branches:** essential and general are separate branches off the busbar, each with RCCB and feeder MCBs.
- **Phase balance:** single-phase feeders spread across R/Y/B so neutral current stays controlled.
- **Essential vs general:** backup changeover feeds only the essential branch.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
