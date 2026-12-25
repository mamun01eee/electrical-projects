# FIG. 20: Automatic Water Level / Pump Controller

**Category:** IPS, Solar, Backup & Control  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Automatic Water Level / Pump Controller diagram](diagram.svg)

## Overview

Tank level decides, controller thinks, contactor switches the pump. Suction and delivery are separate paths: sump → pump suction, then pump → check valve → tank inlet. HIGH and LOW floats ride the water; the pump truly stops at HIGH and restarts at LOW.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Overhead Tank | HIGH / LOW FLOATS | Floats move with the water level between the LOW and HIGH marks. |
| Controller | LEVEL LOGIC | One set of float signals plus the sump dry-run float: no duplicate sensors. |
| Contactor + Overload | PUMP SWITCHING | Supply through MCB and H/O/A selector, contactor and overload to the pump motor. |
| Pump + Motor | SUCTION / DELIVERY | Draws from the sump, delivers through the check valve to the tank inlet. |
| Sump / Source | DRY-RUN GUARD | Sump level falls while the tank fills; its float stops the pump before dry running. |

## Sequence and checks

- **Low level:** controller energises the contactor; pump fills the tank, sump level falls in opposition.
- **High level:** float cuts the contactor: pump stops before overflow, flow dots stop.
- **Usage:** tank level falls back to LOW and the cycle repeats; hysteresis prevents chatter.
- **Manual override:** hand/off/auto selector and overload keep maintenance safe.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
