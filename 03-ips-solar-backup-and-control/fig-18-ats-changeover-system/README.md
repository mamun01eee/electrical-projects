# FIG. 18: ATS / Changeover System

**Category:** IPS, Solar, Backup & Control  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![ATS / Changeover System diagram](diagram.svg)

## Overview

Grid fails, generator starts, load transfers: break-before-make, with a both-open dwell, so the two sources are never connected together and the load is briefly dead during transfer.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Grid | MAINS SOURCE | Normal source; the controller watches its voltage continuously. |
| Generator | AUTO-START | Cranks and builds voltage and frequency only after a grid failure; its rotor turns only while it runs. |
| ATS | INTERLOCKED BLADES | Two blades pivot on the common load bus; mechanical and electrical interlock stops both closing together. |
| ATS Controller | SENSE · START · TRANSFER | Sensing lines from both sources, start signal to the generator, transfer timing. |
| Common Load | ONE LOAD BUS | Fed by whichever blade is closed; dead during the both-open dwell. |

## Sequence and checks

- **Sense:** controller watches grid voltage; failure starts the sequence (alarm lamp), not an instant jump.
- **Start:** generator cranks, builds voltage and frequency, and only then is offered to the load.
- **Transfer:** grid blade opens, both-open dwell, generator blade closes: break-before-make.
- **Return:** grid stable again → transfer back through the same dwell, generator cools down and stops.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
