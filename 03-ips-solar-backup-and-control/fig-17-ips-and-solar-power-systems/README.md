# FIG. 17: IPS & Solar Power Systems

**Category:** IPS, Solar, Backup & Control  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![IPS & Solar Power Systems diagram](diagram.svg)

## Overview

Backup-power work covering the full chain: solar panel and battery on the input side, inverter in the middle, household loads on the output: wired, protected and tested as one system. Charging and discharging are separate steps, never at the same moment on the same wire.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Solar Panel | DC IN | PV array feeds DC into the controller through protected, fused leads. |
| Controller / Inverter | MPPT CHARGE + CONVERT | MPPT charge controller charges the battery; the inverter converts DC to 230 V AC for the loads. |
| Battery | BRANCH, FUSED | Battery bank on a fused branch: charging and discharging are separate steps, never at the same moment. |
| Loads | 230 V AC | Essential household loads on the protected output, separated from heavy loads and tested under load. |

## Sequence and checks

- **Full chain:** solar panel and grid input, charge controller / inverter, battery bank, changeover, protected household load wiring.
- **Battery side:** charging voltage and current set for the battery type, fused leads, low-battery cut-off.
- **Changeover:** grid and IPS outputs interlocked so the inverter can never back-feed the grid.
- **Load check:** essential loads separated from heavy loads, output tested under load.

**Tags:** Solar, IPS / Inverter, Battery, Load wiring

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
