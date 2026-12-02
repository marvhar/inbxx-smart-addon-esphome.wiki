# Buttons

The device has three buttons: **PLUS**, **MINUS** and **ACTION**.

| Press | Meaning |
|-------|---------|
| **Short** | Shorter than 0.5 s |
| **Long** | Hold for at least 1 s (ACTION only) |

## General

- **Display off:** the first press of any button only wakes the display. Nothing else happens.
- **Display timeout:** the display turns off 45 s after the last button press. Any
  edit mode that is still active ends at the same time.
- **Print finished:** if the status light is green, any button press acknowledges it
  and the light changes to standby (see [Lighting](Lighting)).
- **Fault active:** while an error box is shown (or during *System start*), PLUS, MINUS
  and a short ACTION press only keep the display on. A long ACTION press acknowledges
  the fault (see below).

## Pages

PLUS and MINUS switch between the pages while no edit mode is active.
**MINUS** goes to the next page, **PLUS** to the previous one. The order wraps around:

**Main → Setpoints → Profiles → Status → Main**

| Page | Shows | Short ACTION | Long ACTION |
|------|-------|--------------|-------------|
| **Main** | Mode (in `Dry` with remaining time), temperature, humidity, printer state | Change mode: `Off` → `Auto` → `Dry` → `Off` | – |
| **Setpoints** | Target temperature, target humidity, dry time | In edit mode: select the next value | Start / end edit mode |
| **Profiles** | The three profiles; the active one has a frame | In edit mode: activate the highlighted profile | Start / end edit mode |
| **Status** | Heater power, heater limit, heater temperature (with trend arrow), fan speed | – | – |

## Editing the target values

1. Go to the **Setpoints** page.
2. Hold **ACTION** for 1 s. The temperature value is highlighted.
3. **PLUS** / **MINUS** change the highlighted value by 1. The change applies immediately.
4. A short **ACTION** press highlights the next value: temperature → humidity → dry time → temperature.
5. Hold **ACTION** for 1 s again to leave edit mode (or wait until the display turns off).

| Value | Range |
|-------|-------|
| Temperature | 30–55 °C |
| Humidity | 20–100 % |
| Dry time | 1–12 h |

Changing the temperature or humidity sets the *Active Profile* to `None`, because the
values no longer match a profile. The profiles themselves stay unchanged.

## Selecting a profile

1. Go to the **Profiles** page.
2. Hold **ACTION** for 1 s. The active profile is highlighted.
3. **PLUS** moves the highlight up, **MINUS** down (wraps around).
4. A short **ACTION** press activates the highlighted profile. Its temperature and
   humidity become the new target values, and the frame moves to it.
5. Hold **ACTION** for 1 s again to leave edit mode.

Profile names and values can only be changed in Home Assistant (see [Settings](Settings)).

## Acknowledging warnings

Holding **ACTION** for 1 s works on every page:

| Situation | Effect |
|-----------|--------|
| Safety error shown | Same as **Reset Error**. Only accepted once the cause is gone (see [Safety](Safety)). |
| "Door open" shown | Same as **Door Reset**: heating resumes immediately. |

If both are active, the safety error is acknowledged first.
