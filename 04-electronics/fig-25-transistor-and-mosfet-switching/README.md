# FIG. 25: Transistor and MOSFET Switching

**Category:** Electronics  
**Author:** [Abdullah Al Mamun](https://github.com/mamun01eee)  
**Live interactive version:** [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Transistor and MOSFET Switching diagram](diagram.svg)

## Overview

Step by step: a small control signal from a switch, sensor or microcontroller pin passes through a base or gate resistor that limits the drive current, the transistor or MOSFET turns fully on like a closed switch and completes the load circuit to the DC supply, the relay coil or DC load energises, and when the signal stops the device turns fully off and the flyback diode across the inductive load absorbs the voltage spike the coil generates as its magnetic field collapses. The key idea: a few milliamps of control current safely switch amps of load current, with the device either saturated on or cut off, never half on.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Control Input | INPUT | Low-power control signal from a switch, sensor or microcontroller pin. |
| Base / Gate Resistor | DRIVE | Limits base current for a BJT and controls gate charge for a MOSFET; a pull-down keeps it off at rest. |
| BJT / MOSFET | SWITCH | Transistor saturates or MOSFET channel opens fully: load current flows with minimal voltage drop. |
| Relay / DC Load | LOAD | The switched load: relay coil, lamp or small DC motor powered from its own supply rail. |
| Flyback Diode | PROTECTION | Diode across an inductive coil gives turn-off current a safe path, stopping voltage spikes. |
| DC Supply | POWER | Load supply rail, separate from the logic signal; grounds are common so the drive can reference it. |

## Sequence and checks

- **BJT drive:** For a 2N2222 switching a 100 mA relay, base current of about 5 mA (gain forced to 20) saturates it. Base resistor = (5 V minus 0.7 V) / 5 mA, about 820 ohm.
- **MOSFET drive:** An IRF540N needs gate voltage well above its threshold: drive the gate to 10 V for full on, with a 100 ohm gate resistor and a 10 k pull-down so it stays off at power-up.
- **Saturation:** Drive hard enough to saturate the BJT or fully enhance the MOSFET, so voltage across it is near zero and it runs cool.
- **Flyback diode:** A 1N4007 across any relay coil, solenoid or DC motor is compulsory. Without it the turn-off spike can reach hundreds of volts and destroy the transistor.
- **Ratings:** Check collector or drain current and voltage against the load with at least 50 percent margin, and add a heatsink for continuous currents above about 1 A.
- **Use:** Relay drivers, motor and fan switching, LED strips, solenoid valves, Arduino and PLC output stages.
- **Test:** Apply the control signal and measure load voltage and the small saturation voltage across the device. It should stay cool after a few minutes at full load.

**Tags:** Transistor, MOSFET, Switching

---

[Back to all 30 projects](../../README.md) | [Live portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/) | [GitHub profile](https://github.com/mamun01eee)
