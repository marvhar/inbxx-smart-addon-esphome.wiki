# Sensors

| Entity | Unit | Description |
|--------|------|-------------|
| **Temperature** | °C | Chamber temperature (SHT4x). |
| **Relative Humidity** | % | Chamber humidity (SHT4x). |
| **Heater Temperature** | °C | Temperature at the heating element (NTC). |
| **Door** | open/closed | Detected from a temperature drop while the heater is heating – there is no door contact. Only active while heating is wanted; an open door pauses heating. |
| **Input Printer State** | running | Signal from the printer: on = printing. |
| **Dry Remaining** | min | Remaining dry time in `Dry` mode, otherwise 0. |
| **System Error** | Text | Current safety state (see below). |

## System Error

| Text | Meaning |
|------|---------|
| System OK | Everything fine. |
| System start | Waiting for valid sensor values after boot (no heating yet). |
| SHT reading Error | Chamber sensor missing, implausible or not updating. |
| NTC reading Error | Heater sensor missing, implausible or not updating. |
| Heater max. time | Heater ran at full power for too long. |
| Chamber overtemp. | Chamber temperature above the safety limit. |
| Heater overtemp. | Heater temperature above the safety limit. |
| Heater no effect | Heater at full power, but its temperature does not rise. |
| Heater stuck on | Heater temperature keeps rising although the heater is off. |

Every error except *System start* turns heating off and stays active until it is
acknowledged with **Reset Error** (or by holding the action button on the device for 1 s).
