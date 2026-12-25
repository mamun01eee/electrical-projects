# FIG. 23: Regulated DC Power Supply

**Category:** Electronics  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Regulated DC Power Supply diagram](diagram.svg)

## Overview

Step by step: 230 V AC enters through a fuse and switch, the 12-0-12 V transformer steps it down and isolates it from the mains, the four 1N4007 diodes in a bridge rectify both halves of the AC wave, the 2200 uF capacitor charges on each peak and supplies the load between peaks to smooth the ripple, and the LM7805 regulator then holds a fixed 5 V DC output even when the input or load current changes. Each block has one job: isolation, rectification, smoothing, then regulation. This is the classic supply for logic boards, sensors and small control circuits that need a clean, steady 5 V rail.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| AC Input | INPUT | Fused 230 V AC mains input; fuse protects the transformer primary against faults. |
| Step-Down Transformer | ISOLATION | Steps 230 V down to 12-0-12 V AC and isolates the low-voltage side from the mains. |
| Bridge Rectifier | RECTIFICATION | Four 1N4007 diodes in a bridge convert both half-cycles of AC into pulsating DC. |
| Filter Capacitor | SMOOTHING | A 2200 uF capacitor charges at the peaks and supplies the load between peaks, cutting ripple. |
| LM7805 Regulator | REGULATION | LM7805 holds a fixed 5 V output; it needs about 2 V headroom, so input stays above 7 V. |
| DC Output | OUTPUT | Clean regulated 5 V DC for logic and control circuits; a heatsink is fitted for higher current. |

## Sequence and checks

- **Transformer:** 12-0-12 V, 1 A gives about 17 V peak after the bridge, safely above the 7 V minimum the 7805 needs, with headroom for mains dips.
- **Bridge diodes:** 1N4007 diodes (1 A, 1000 V) conduct in pairs on alternate half cycles, so the output is full-wave rectified at 100 Hz ripple.
- **Filter capacitor:** 2200 uF, 25 V. Bigger capacitance means less ripple: roughly 1 V of ripple at 0.5 A load with this value.
- **Regulator:** LM7805 holds 5 V within about 4 percent up to 1 A. Put 0.33 uF at its input and 0.1 uF at its output, close to the pins, to stop oscillation.
- **Heat calculation:** Heat in the regulator is (input voltage minus 5 V) x load current. At 12 V in and 0.5 A out that is 3.5 W, so fit a heatsink above about 0.5 A.
- **Use:** Arduino and logic boards, sensor supplies, relay driver boards and bench testing of small circuits.
- **Test safely:** Measure the unregulated DC first (about 15 to 17 V), then the regulated 5 V, then check ripple with the load connected. Never touch the primary side while powered.

**Tags:** Power Supply, LM7805, Rectifier

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
