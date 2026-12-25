# FIG. 24: SMPS Power Supply

**Category:** Electronics  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![SMPS Power Supply diagram](diagram.svg)

## Overview

Step by step: fused mains passes an EMI filter that keeps switching noise off the supply line, a bridge rectifier and bulk capacitor make a high DC bus of about 325 V, a PWM controller switches a MOSFET on and off about 65,000 times per second, each pulse pushes energy through a small high-frequency transformer that also isolates the output from the mains, the secondary is rectified by a fast diode and smoothed by an LC filter to 12 V DC, and an optocoupler sends the output voltage back to the controller so it adjusts the pulse width and holds 12 V exact under any load. Because the MOSFET is either fully on or fully off, very little power is wasted as heat, which is why an SMPS is small, light and efficient.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| AC Input + EMI Filter | INPUT | Fused mains input with EMI filter and inrush limiter, keeping switching noise off the line. |
| Bridge + DC Bus | PRIMARY DC | Bridge rectifier and bulk capacitor make roughly 325 V DC from 230 V AC (230 x 1.414). |
| PWM + MOSFET Switch | SWITCHING | PWM controller drives the MOSFET on and off about 65,000 times a second; duty cycle sets output. |
| HF Transformer | ISOLATION | Small ferrite transformer transfers energy at high frequency and isolates output from mains. |
| Secondary Rectifier | RECTIFICATION | Fast-recovery diode rectifies the high-frequency secondary waveform into DC pulses. |
| Output Filter + Feedback | REGULATION | LC filter smooths 12 V DC; an optocoupler feeds output voltage back across the isolation barrier. |

## Sequence and checks

- **DC bus:** 230 V AC rectified gives about 325 V DC (230 x 1.414). The bulk capacitor stays charged after unplugging: discharge it before testing.
- **PWM control:** The controller changes duty cycle, not voltage. More load means wider pulses, less load means narrower pulses, output stays at 12 V.
- **MOSFET switch:** A 600 V class MOSFET (for example 6N60) handles the bus voltage with margin. Gate drive must be fast and clean to keep switching loss low.
- **HF transformer:** At 65 kHz the transformer core can be far smaller than a 50 Hz transformer of the same power, and it provides safety isolation.
- **Feedback:** The optocoupler is the only path back across the isolation barrier. Primary and secondary grounds must never be joined.
- **Use:** Phone and laptop chargers, LED drivers, control panel 12 V and 24 V supplies, IPS charger sections.
- **Test safely:** Use an isolation transformer and a series lamp for first power-up. Measure the secondary first; treat every primary-side part as live at 325 V.

**Tags:** SMPS, MOSFET, Isolation

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
