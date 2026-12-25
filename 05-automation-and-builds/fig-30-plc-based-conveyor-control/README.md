# FIG. 30: PLC-Based Conveyor Control

**Category:** Automation & Builds  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![PLC-Based Conveyor Control diagram](diagram.svg)

## Overview

Industrial automation in one line: sensors and push buttons into the PLC, logic inside, contactors and lamps out: with overload and emergency stop hardwired, never only in software.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Sensors | INPUTS | Photo-eye detects product, limit switches confirm position; inputs wired to PLC terminals. |
| Push Buttons | OPERATOR INPUTS | Start/stop are PLC inputs; emergency stop is hardwired in the contactor circuit as well. |
| PLC Controller | CONTROL LOGIC | Ladder logic sequences the conveyor, counts product and raises jam alarms after a timer. |
| Contactor Output | OUTPUTS | PLC outputs drive contactors through interposing relays where load current demands it. |
| Conveyor Motor | DRIVEN LOAD | Motor with overload relay; its trip contact feeds back to the PLC as a fault input. |

## Sequence and checks

- **Safety:** E-stop and overload act in hardware; PLC only monitors and reports.
- **Sequence:** downstream conveyor starts first, stops last: no product pile-up.
- **Diagnostics:** input/output LEDs and HMI alarm text make faults quick to find.

**Tags:** PLC, Conveyor, Automation

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
