# FIG. 26: 555 Timer Control Circuit

**Category:** Electronics  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![555 Timer Control Circuit diagram](diagram.svg)

## Overview

Step by step: supply goes to pin 8 and ground to pin 1, the timing capacitor charges through RA and RB toward the supply until it reaches two-thirds of the supply voltage, the internal comparator then flips the output at pin 3 low and discharges the capacitor through RB and pin 7 down to one-third of the supply, then the cycle repeats by itself. This charge and discharge loop makes a continuous pulse train whose frequency and duty cycle are set only by RA, RB and C. Pin 4 is reset: hold it low and the output stops at once, which makes a simple enable or stop input for control work.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| DC Supply | POWER | Supply to pin 8, ground to pin 1; a 0.1 uF capacitor across the supply keeps it stable. |
| Timing Resistors | TIMING | RA and RB set charge and discharge paths of the timing capacitor, fixing frequency and duty cycle. |
| Timing Capacitor | TIMING | Capacitor charges toward two-thirds of supply and discharges to one-third, cycling the output. |
| 555 Timer IC | CONTROL | Internal comparators watch pins 2 and 6; pin 4 reset is tied high and pin 5 has a 10 nF capacitor to ground. |
| Output Pin 3 | OUTPUT | Pin 3 swings between near ground and near supply, sourcing or sinking up to about 200 mA. |
| LED / Relay Load | LOAD | LED with series resistor, buzzer or relay through a transistor for heavier loads. |

## Sequence and checks

- **Frequency:** f = 1.44 / ((RA + 2RB) x C). Example: RA 1 k, RB 10 k, C 10 uF gives about 6.9 Hz, good for a flashing beacon.
- **Duty cycle:** Output high time depends on RA + RB, low time on RB alone, so duty is always above 50 percent in this basic connection. Add a diode across RB for 50 percent or less.
- **Pins:** Pin 2 trigger and pin 6 threshold watch the capacitor, pin 5 control voltage sets the levels, pin 7 is the discharge switch, pin 3 is the output (up to 200 mA).
- **Supply:** NE555 runs from 4.5 to 16 V. Fit 0.1 uF across the supply pins and 0.01 uF from pin 5 to ground for stable timing.
- **Output stage:** Pin 3 can drive an LED with a resistor directly. For a relay or motor, add a transistor stage with a flyback diode.
- **Use:** Flashing lights, buzzers, delay and pulse generation, PWM dimming, clock signals for counters and control circuits.
- **Test:** Measure pin 3 with a multimeter frequency range or an LED, then change RB or C and confirm the frequency follows the formula.

**Tags:** 555 Timer, Oscillator, Control

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
