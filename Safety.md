# Safety

The firmware runs a safety loop **every second**: check the sensors, supervise the
heater, latch faults, then set heater and fan. Heating is only possible while no
fault is active.

## Protection layers

| Layer | How it works |
|-------|--------------|
| **Target temperature limit** | Target temperature can only be set between 30 and 55 °C – at least 5 K below the chamber shutdown limit. |
| **Heater power limiter** | Predicts the heater temperature 30 s ahead (current value + rise rate) and reduces the maximum power linearly from 50 °C to 0 % at 58 °C. Keeps the heater well below the thermal fuse. Visible as *Heater Limit*. |
| **Safety gate** | The thermostat never drives the heater directly. Its output passes a gate that applies the limiter and forces 0 % on any fault. |
| **Fault latch** | A detected fault switches the heater off and stays active until it is acknowledged – even if the cause disappears on its own. |
| **Fan protection** | The fan removes heat from the heater (see below) and runs at full speed on heat-related faults. |
| **Thermal fuse (hardware)** | KSD9700 bimetal switch (70 °C) as the last line of defence, independent of the firmware. |

## Monitored faults

| Error (*System Error*) | Triggered when |
|------------------------|----------------|
| **System start** | After boot, until both sensors deliver valid values. If this takes longer than 30 s, the actual sensor fault is shown. |
| **SHT reading Error** | Chamber sensor: no new value for 20 s, invalid value or below 10 °C (broken wire). |
| **NTC reading Error** | Heater sensor: no new value for 20 s, below 10 °C (broken wire) or above 100 °C (short circuit). |
| **Chamber overtemp.** | Chamber temperature ≥ 60 °C. |
| **Heater overtemp.** | Heater temperature ≥ 65 °C. |
| **Heater max. time** | Heater ran at full power (≥ 90 %) for more than 60 min without a break. |
| **Heater no effect** | Heater at full power for 3 min, but its temperature rose less than 5 K (heater defect or NTC detached). Only checked while the heater is below 55 °C. |
| **Heater stuck on** | Heater is off, but 2 min later its temperature still rises by more than 5 K and is more than 10 K above the chamber (MOSFET stuck on). |

Sensor faults take priority over heater faults. The time-based heater checks only
run while both sensors are valid.

## What happens on a fault

1. The heater is switched off immediately and kept off every second.
2. The thermostat is set to off.
3. The display shows the error box and wakes up; the status light blinks red.
4. On *Chamber overtemp.*, *Heater overtemp.* and *Heater stuck on* the fan runs at 100 %.

## Acknowledging a fault

Press **Reset Error** in Home Assistant or hold the action button on the device for
1 s. The reset is **only accepted if all checks currently pass** (sensors valid,
temperatures below the limits). Afterwards the previous mode resumes automatically.

## Fan and residual heat

The highest of these requests sets the fan speed:

- **Heating:** at least 40 %, rising with heater power.
- **Heater temperature:** ramps from 0 % at 45 °C to 100 % at 55 °C.
- **After-run:** after the heater switches off, at least 60 s and until the heater
  is less than 5 K above the chamber. Without a valid heater sensor: a fixed 3 min.
- **After a reboot:** runs if the heater is more than 15 K hotter than the chamber.
- **Heat-related fault:** 100 %.

## Open door

An open door is detected when the chamber temperature drops by at least 1.5 K
within 2 minutes **although the heater is heating** – with the door closed, the
chamber cannot cool down while the heater is on. Normal cooling while the heater
is paused therefore never triggers the warning.

Heating pauses until the temperature stops falling or rises again, or until the
warning is cleared with **Door Reset**. The check is only active while heating is wanted.
