# FIG. 27: Op-Amp Sensor Amplifier

**Category:** Electronics  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Op-Amp Sensor Amplifier diagram](diagram.svg)

## Overview

Step by step: the sensor (a shunt, thermistor divider, photodiode or similar) produces only a few millivolts that change with current, temperature or light, a small protection network guards the input against spikes, the LM358 op-amp in non-inverting connection amplifies that signal by a gain set by two resistors, an output RC filter removes noise, and the resulting 0 to 5 V signal goes to a meter or an ADC input of a controller that can read it accurately. The op-amp input draws almost no current, so it does not disturb the sensor, while its output can drive the next stage with ease.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Sensor | INPUT | Sensor such as a shunt, thermistor divider or photodiode gives a small voltage that changes with the quantity. |
| Input Protection | PROTECTION | Series resistor and clamp diodes protect the op-amp input from spikes and over-voltage. |
| Non-Inverting Amplifier | AMPLIFICATION | Signal enters the non-inverting input (pin 3); high input impedance does not load the sensor. |
| Gain Resistors | GAIN SETTING | Gain = 1 + Rf/R1; for example Rf 100 k and R1 10 k give a gain of 11. |
| Output Filter | FILTERING | Small RC filter removes noise and ripple before the signal is measured. |
| ADC / Controller | OUTPUT | Amplified 0 to 5 V signal feeds a microcontroller ADC, meter or controller input. |

## Sequence and checks

- **Gain calculation:** Gain = 1 + Rf/R1. With R1 1 k and Rf 99 k, gain is 100, so 30 mV from a current shunt becomes 3 V at the output.
- **Resistors:** Use 1 percent metal film resistors for Rf and R1 so the gain, and therefore the reading, stays accurate and repeatable.
- **Supply:** LM358 runs from a single 5 to 12 V supply and its output swings close to ground, which suits single-supply sensor work.
- **Offset:** For very small signals, record the output with zero input and subtract that offset during calibration.
- **Filtering:** A 1 k resistor and 0.1 uF capacitor at the output cut high-frequency noise before the ADC without slowing real changes.
- **Use:** Current sensing for IPS and motor protection, temperature measurement, light sensing, load cells and other sensor interfaces.
- **Test:** Apply a known small input from a divider, measure input and output, and confirm the ratio equals the calculated gain.

**Tags:** Op-Amp, Sensor, Amplifier

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
