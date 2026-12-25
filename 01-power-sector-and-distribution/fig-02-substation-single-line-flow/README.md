# FIG. 02: Substation Single-Line Flow

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Substation Single-Line Flow diagram](diagram.svg)

## Overview

One incoming supply, stepped down and split into protected feeders: with power-factor correction branched from the LT bus, CT/PT-fed relay protection, metering, lightning arrester and a common earth grid.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| 11 kV Incomer | HT SIDE | Isolator and circuit breaker / fuse protection on the 11 kV incoming line. |
| Transformer | 11 kV / 400 V | Steps down to LT; neutral and tank earthed to the common grid. |
| LT Switchgear | LOW-TENSION SIDE | Main ACB/MCCB incomer with kWh metering, feeding the DB and the PFI branch. |
| PFI Plant | POWER FACTOR | Capacitor bank branched from the LT bus: it corrects the load, it is not fed from the load. |
| Protection Relay | CT + PT | Current and voltage transformers sense the LT incomer; the relay trips the LT breaker on fault. |
| Lightning Arrester | SURGE PATH | Connected from the HT line straight to the earth grid. |
| Distribution Board | FEEDERS OUT | Each outgoing feeder protected and labelled. |
| Earth Grid | NEUTRAL EARTHING | Neutral, tank, arrester and DB bonded to one tested earth grid. |

## Sequence and checks

- **HT side:** 11 kV incoming through isolator and breaker to the transformer primary; arrester guards against surges.
- **Transformer:** 11 kV → 400 V; oil level, temperature, Buchholz relay and earthing checked on inspection.
- **LT side:** LT switchgear feeds the DB; PFI branch corrects power factor; CT/PT relay watches for faults.
- **Feeders out:** each feeder protected and labelled, so a fault isolates one load, not the whole plant.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
