# FIG. 19: Hybrid Solar IPS System

**Category:** IPS, Solar, Backup & Control  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Hybrid Solar IPS System diagram](diagram.svg)

## Overview

Solar charges by day, battery carries the night, grid tops up when needed. Each inverter port is separate: PV in, battery bidirectional, AC out through the DB, grid in through changeover with anti-backfeed.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Solar Panel | PV PORT · DC BREAKER + SPD | Array through DC protection to the PV port; frame earthed. |
| Hybrid Inverter | FOUR PORTS | PV, battery, AC output and grid ports kept separate and labelled. |
| Battery Bank | BIDIRECTIONAL · FUSED | Charges by day, discharges at night, stops at low-voltage disconnect to protect battery life. |
| Essential Loads | AC OUT VIA DB | Inverter AC output feeds loads through the distribution board protection. |
| Grid Input | CHANGEOVER · ANTI-BACKFEED | Grid charges when solar is short; the inverter can never feed back into the grid. |

## Sequence and checks

- **Day:** sun rays hit the panel, PV charges the battery and carries loads.
- **Night:** battery discharges through the inverter to essential loads.
- **Low battery:** discharge stops at LVD; grid charging takes over so backup is ready.
- **Protection:** DC breaker and SPD on PV, fused battery leads, earthing bonded.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
