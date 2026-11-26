# Settings

All settings are stored on the device and survive reboots and firmware updates.

| Entity | Range | Description |
|--------|-------|-------------|
| **Profile 1–3 Name** | max. 10 chars | Name shown on the display. |
| **Profile 1–3 Temperature** | 30–55 °C | Target (maximum) chamber temperature of the profile. |
| **Profile 1–3 Humidity** | 20–100 % | Humidity setpoint of the profile. |
| **Dry Duration** | 1–12 h | Duration of `Dry` mode. |
| **LED Standby Timeout** | 1–60 min | How long the status light stays white in standby. |
| **Status LED Count** | 0–60 | Number of LEDs in segment 1 (status light). `0` = not installed. |
| **Extended LED Count** | 0–60 | Number of LEDs in segment 2 (extended light). `0` = not installed. |

Changes to the active profile apply immediately. The LED counts are under the
device's *Configuration* section; both segments together support up to 60 LEDs.
