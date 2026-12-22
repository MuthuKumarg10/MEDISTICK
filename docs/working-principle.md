# Working principle

![Presence logic](../media/diagrams/working-principle.svg)

The Arduino reads the sensors, compares values with predefined thresholds and sends them through the ESP-01 to Blynk. Entry or exit triggers notifications. UV and blue lights can also be switched from the app.

**Safety note:** the sources do not say whether a manual UV command is blocked while a baby is present. A hardware or firmware interlock must be confirmed.

## Frequency and wavelength notes (team analysis)
| Source | Range | Note |
|---|---|---|
| Sound sensor | 20 Hz–20 kHz | Passive receiver |
| Pulse sensor | 660 nm, 880–940 nm | Low intensity |
| Ultrasonic | 40 kHz | Non-ionising |
| Blue light | 430–490 nm | Controlled use only |
| UV-C | 200–280 nm | Exposure hazard |

This is a descriptive analysis, not a safety test.

[Back to README](../README.md)
