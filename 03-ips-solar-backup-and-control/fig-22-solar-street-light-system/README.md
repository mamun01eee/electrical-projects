# FIG. 22: Solar Street Light System

**Category:** IPS, Solar, Backup & Control  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Solar Street Light System diagram](diagram.svg)

## Overview

A complete off-grid light: PV panel charges a battery through a controller by day, the LED lamp runs dusk-to-dawn at night, pole earthed and protected.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| PV Panel | GENERATION | Panel sized for nightly load plus cloudy-day autonomy, tilted and facing the sun path. |
| Charge Controller | CONTROL | MPPT controller charges efficiently and switches the lamp on at dusk, off at dawn. |
| Battery | STORAGE | Battery stores daytime energy; depth of discharge limited to protect life. |
| LED Lamp | LOAD | LED luminaire chosen by lux requirement, not just watts. |
| Pole & Earthing | STRUCTURE | Pole foundation, cable protection and earthing against lightning and faults. |

## Sequence and checks

- **Sizing:** nightly watt-hours first, then panel and battery with autonomy days.
- **Protection:** fuse at battery, surge protection on panel and lamp lines.
- **Maintenance:** panel cleaning and battery health check keep output up.

**Tags:** Solar, Street lighting, Off-grid

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
