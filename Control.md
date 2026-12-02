# Control

| Entity | Type | Description |
|--------|------|-------------|
| **System Mode** | Select | `Off` – no heating. `Auto` – heat during printing (with *Printer Coupling*), otherwise only to hold the target humidity (with *Humidity Hold*). `Dry` – heat continuously for the *Dry Duration*, then switch to the *Dry End Mode*. |
| **Active Profile** | Select | `Profile 1–3` loads that profile's target temperature and humidity. `None` keeps the current target values (e.g. set via the device buttons). |
| **Printer Coupling** | Switch | Only for `Auto`. **On**: while the printer is printing, heat to the target temperature. **Off**: ignore the printer, only hold the target humidity. |
| **Humidity Hold** | Switch | Only for `Auto`. **On** (default): outside of printing, heat to keep the humidity at the target value. **Off**: no humidity hold – with *Printer Coupling* `Auto` then only heats while printing, without it `Auto` does not heat at all. |
| **Dry End Mode** | Select | Mode after the dry time has elapsed: `Auto` or `Off`. |
| **Target Temperature** | Number (°C) | Target (maximum) chamber temperature, 30–55 °C – same as on the *Setpoints* page of the device. Changing it sets *Active Profile* to `None`. |
| **Target Humidity** | Number (%) | Target humidity for *Humidity Hold* – same as on the *Setpoints* page of the device. Changing it sets *Active Profile* to `None`. |
| **Reset Error** | Button | Acknowledges a safety error. Only works once the cause is gone (see *System Error* on [Sensors](Sensors)). |
| **Door Reset** | Button | Clears the "door open" warning after closing the door, so heating resumes immediately. |
| **Reboot** | Button | Restarts the device. |

**Humidity hold:** heating starts when the humidity is 3 % above the target humidity and
stops when it falls below it again. The target temperature is always the upper limit.
