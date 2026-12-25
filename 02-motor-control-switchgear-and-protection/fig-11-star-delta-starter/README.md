# FIG. 11: Star-Delta Starter

**Category:** Motor Control, Switchgear & Protection  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Star-Delta Starter diagram](diagram.svg)

## Overview

Start in star to cut starting current, run in delta for full torque. KM1 feeds U1/V1/W1 through the overload; KM3 feeds U2/V2/W2 with correct phase rotation (L1→W2, L2→U2, L3→V2); KM2 bridges U2/V2/W2 for star. Star and delta are never joined on a common bus.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| KM1 Main | LINE CONTACTOR | Closes first and stays closed; overload in the line, set to motor full-load current. |
| KM2 Star | START | Bridges U2-V2-W2; each winding sees 1/√3 voltage, starting current about one-third. |
| KM3 Delta | RUN | Feeds U2/V2/W2 with phase rotation preserved so the motor keeps turning the same way. |
| Timer KT + Interlocks | NC INTERLOCKS | KT timed contacts change over star to delta; KM3/KM2 NC interlocks stop both closing together: a dead short. |
| Motor | SIX TERMINALS | U1 V1 W1 top, U2 V2 W2 bottom: both ends of every winding brought out. |

## Sequence and checks

- **Star start:** KM1 + KM2 close; rotor speed ramps up (bar above the control ladder).
- **Dead time:** KM2 opens, brief pause, then KM3 closes: watch STAR lamp, gap, then Δ lamp.
- **Delta run:** full voltage, full torque. STOP drops KM1 and resets the timer for the next start.
- **Overload:** in the line here, so set to full-load current; if placed inside the delta loop it would be set to 0.58 × FLC: placement decides the setting.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
