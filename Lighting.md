# Lighting

One WS2811 strip with two segments: segment 1 starts at the first LED,
segment 2 follows directly after it.

| Entity | Description |
|--------|-------------|
| **Light** | Status light (segment 1). Set automatically by the firmware – manual changes are overwritten on the next status change. |
| **Extended Light** | Free to use (e.g. chamber lighting), fully controllable from Home Assistant. |

## Status colors

| Color | Meaning |
|-------|---------|
| Red, blinking | Safety error |
| Yellow, blinking | Door open |
| Blue | Printing |
| Green | Print finished (a button press on the device acknowledges it) |
| White | Standby, until the *LED Standby Timeout* expires |
| Off | Standby after the timeout |
