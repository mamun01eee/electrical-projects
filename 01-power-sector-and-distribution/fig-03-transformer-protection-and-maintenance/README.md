# FIG. 03: Transformer Protection & Maintenance

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Transformer Protection & Maintenance diagram](diagram.svg)

## Overview

The tank is only half the story: the conservator, Buchholz relay in the connecting pipe, breather, temperature indicator and electrical protection keep the transformer alive.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Transformer Tank | CORE + WINDINGS IN OIL | Main tank with HV and LV bushings; tank earthed with its own earth lead. |
| Conservator | SEPARATE OIL RESERVOIR | Elevated separate vessel; oil expands into it, air space sits above the oil. |
| Buchholz Relay | IN THE PIPE | Sits in the pipe between tank and conservator. Slow gas collection raises the alarm; a sudden oil surge trips the breaker directly. |
| Silica-Gel Breather | CONSERVATOR AIR SPACE | Air entering the conservator air space is dried; pink gel is saturated and must be changed or reactivated. |
| Oil Temperature (OTI) | GREEN SAFE · RED HOT | Dial on the tank: green zone on the left, red danger zone on the right. |
| 87T / REF / OC · EF Relay | ELECTRICAL PROTECTION | Differential (87T), restricted earth fault and overcurrent/earth-fault elements fed from HV and LV CTs, tripping the HV breaker. |
| Lightning Arrester | HV BUSHING | Surge path from the HV line to its own earth lead. |
| Earthing | TANK + NEUTRAL SEPARATE | Tank earth and neutral earth are separate leads to the common earth grid. |

## Sequence and checks

- **Buchholz relay:** slow gas from an incipient fault collects and raises the **alarm**; a violent internal fault sends an oil surge that **trips directly**: alarm first is not guaranteed for a major fault.
- **Oil temperature:** watched against load; overheating shortens insulation life fast.
- **Breather:** connected to the conservator air space, not in series with the oil path.
- **Earthing:** tank, neutral and arrester each earthed with tested continuity.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
