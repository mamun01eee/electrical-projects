# FIG. 09: Substation Battery & DC Control Supply

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Substation Battery & DC Control Supply diagram](diagram.svg)

## Overview

Breakers and relays need power even when AC fails: battery bank and charger feed a DC distribution board for trip coils, relays and indication.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| AC Supply | CHARGER INPUT | Station AC feeds the battery charger; loss of AC raises an alarm, DC carries on. |
| Battery Charger | CHARGING | Charger keeps the bank on float charge and can boost after a discharge. |
| Battery Bank | STORED ENERGY | Series battery bank stores energy for tripping and control during AC failure. |
| DC Distribution | DC BOARD | DC board splits supply to each bay with its own MCB; polarity marked on every way. |
| Trip & Relay Loads | CONTROL LOADS | Trip coils, protection relays and indication lamps run from DC so protection works during a fault. |

## Sequence and checks

- **Why DC:** the fault that needs tripping often kills AC first: DC guarantees the trip.
- **Maintenance:** electrolyte level, terminal torque and float voltage checked on schedule.
- **Earth fault watch:** DC system insulation monitored; a first earth fault is found before it causes a false trip.

**Tags:** DC supply, Battery charger, Protection

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
