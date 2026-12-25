# FIG. 21: Voltage Stabilizer & Over/Under Voltage Protection

**Category:** IPS, Solar, Backup & Control  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Voltage Stabilizer & Over/Under Voltage Protection diagram](diagram.svg)

## Overview

Sense the incoming voltage, change taps on the single tapped auto-transformer winding to correct it, and trip the output only if correction is not enough. Sensing and feedback are separate from the power path.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Input Supply | FLUCTUATING MAINS | Power path enters the tapped winding; a separate sensing branch samples it. |
| Tapped Auto-Transformer | ONE WINDING · RELAY TAPS | Tap relays select turns on the single winding to step voltage up or down. |
| Control Board | SENSE + FEEDBACK | Input sensing and output feedback compared against the safe window around 230 V. |
| Trip Relay | OVER / UNDER | Disconnects after a short delay if voltage stays outside the window, reconnects when healthy. |
| Load | STEADY 230 V | Fridge, TV and sensitive loads see a steady voltage. |

## Sequence and checks

- **Tap correction:** watch the tap arm step across as input voltage drifts.
- **Over/under trip:** output disconnects (lamp out, flow stops), then reconnects after the delay.
- **Feedback:** output sensing closes the loop so correction is verified, not assumed.

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
