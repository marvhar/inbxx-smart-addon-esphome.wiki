# Control

| Entity | Type | Description |
|--------|------|-------------|
| **System Mode** | Select | `Off` – no heating. `Auto` – heat during printing (with *Printer Coupling*), otherwise only to hold the humidity setpoint (with *Humidity Hold*). `Dry` – heat continuously for the *Dry Duration*, then switch to the *Dry End Mode*. |
| **Active Profile** | Select | `Profile 1–3` loads that profile's temperature and humidity setpoints. `None` keeps the current setpoints (e.g. set via the device buttons). |
| **Printer Coupling** | Switch | Only for `Auto`. **On**: while the printer is printing, heat to the target temperature. **Off**: ignore the printer, only hold the humidity setpoint. |
| **Humidity Hold** | Switch | Only for `Auto`. **On** (default): outside of printing, heat to keep the humidity at the setpoint. **Off**: no humidity hold – with *Printer Coupling* `Auto` then only heats while printing, without it `Auto` does not heat at all. |
| **Dry End Mode** | Select | Mode after the dry time has elapsed: `Auto` or `Off`. |
| **Chamber Thermostat** | Climate | Shows the chamber temperature, target temperature and whether heating is active. It is controlled by the firmware – use *System Mode* and the profiles instead of changing it here. |
| **Reset Error** | Button | Acknowledges a safety error. Only works once the cause is gone (see *System Error* on [Sensors](Sensors)). |
| **Door Reset** | Button | Clears the "door open" warning after closing the door, so heating resumes immediately. |
| **Reboot** | Button | Restarts the device. |

**Humidity hold:** heating starts when the humidity is 3 % above the setpoint and
stops when it falls below the setpoint. The target temperature is always the upper limit.
