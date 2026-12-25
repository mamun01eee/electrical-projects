# FIG. 13: Switchgear Experiment

**Category:** Motor Control, Switchgear & Protection  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Switchgear Experiment diagram](diagram.svg)

## Overview

Experimental work with switchgear: how breakers, contactors and protective devices behave under switching and fault conditions, and how protection is coordinated in a panel. The isolator is drawn open, so no flow reaches the load.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Supply | INCOMER | Incoming supply to the switchgear experiment: isolated and proved dead before work. |
| Isolator | SHOWN OPEN | Visible isolation point, drawn open so no flow reaches the load; never used to break load current. |
| Breaker | ON · TRIPS ON FAULT | Circuit breaker protects the feeder and trips automatically under fault conditions. |
| Load | FEEDER | Outgoing feeder to the load: dead while the isolator is open. |
| Earth Switch | OPEN · SAFETY EARTH | Applied only after isolation and proving dead: isolate, prove dead, earth, then work. |

## Sequence and checks

- **Switching behaviour:** how breakers and contactors make and break load current, and why contact rating matters.
- **Protection coordination:** upstream device, downstream device and cable protected in the right order.
- **Fault response:** overload (thermal, slow) versus short-circuit (magnetic, instant) tripping.
- **Safe isolation:** lock-out, prove dead, apply earth switch, then work.

**Tags:** Switchgear, Protection, Contactors

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
