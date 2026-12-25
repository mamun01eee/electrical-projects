# FIG. 06: Earthing & Lightning Protection

**Category:** Power Sector & Distribution  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Earthing & Lightning Protection diagram](diagram.svg)

## Overview

Lightning and fault current need a deliberate, low-resistance path to earth. Current flows from equipment to earth through bonding conductors: the earth bar is the destination, not the source.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Air Terminal | INTERCEPT POINT | Highest planned point intercepts the strike. |
| Down Conductor | STRAIGHT RUN | Straight bonded run with a test link, down to the earth pit. |
| Earth Pit | ELECTRODE | Electrode with test link; resistance measured and recorded, not assumed. |
| Equipment Earthing | BONDING BRANCH | Panel and motor bodies bonded to the earth bar; fault current flows equipment → earth. |
| Surge Arrester | SERVICE ENTRANCE | Guards the incoming service line against surges. |
| SPD | INSIDE THE DB | Surge protective device between live and protective earth inside the distribution board: a different device in a different place from the arrester. |

## Sequence and checks

- **Air terminal:** intercepts the strike at the planned point; dots flow only during the strike.
- **Down conductor:** straight run, test link for measurement, no sharp bends.
- **Bonding:** equipment bonded as branches to the one earth bar so everything rises together.
- **Arrester vs SPD:** arrester at the service entrance, SPD in the DB between live and PE.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
