# Hardware

The Arduino Nano ESP32 runs at **3.3 V**, and its inputs are **not 5 V tolerant**.
Parts of the original add-on are supplied with 5 V, so two small modifications are
required **before you use this firmware**. Without them the heater temperature is
read incorrectly – the safety checks then react to wrong values – and the ESP32 can
be damaged in the long run.

> [!WARNING]
> Disconnect the add-on from mains power and USB before you start.

| # | Modification | Why |
|---|--------------|-----|
| 1 | [NTC supply on 3.3 V](#1-ntc-supply-on-33-v) | Correct heater temperature readings |
| 2 | [Buttons and display on 3.3 V](#2-buttons-and-display-on-33-v) | Protects the ESP32 inputs, prevents wrong NTC readings |

## 1. NTC supply on 3.3 V

The NTC voltage divider – a 10 kΩ pull-up resistor to the supply and the 100 kΩ NTC
to GND, measured on **A7** – must be powered from the **3.3 V pin** of the Nano ESP32,
not from 5 V.

**Why:** the ESP32 ADC only measures up to about 3.1 V. With a 5 V supply the input
voltage is outside that range, so the heater temperature is read wrongly, and the
input can be damaged.

![NTC voltage divider wired to 3.3 V](images/ntc_3v3_wiring.jpg)

## 2. Buttons and display on 3.3 V

In the original design the buttons on the HMI board switch **5 V** to the ESP32
inputs. A 5 V level on a 3.3 V input flows through the chip's internal protection
diodes into its supply. This disturbs the analog measurements – most noticeably the
NTC: holding a button for a few seconds can make the heater temperature jump by
more than 10 K and trigger the fault **Heater stuck on** (see [Safety](Safety)).
Over time it can also damage the ESP32.

The fix is to supply the whole HMI board – buttons **and** display – with 3.3 V
instead of 5 V. The display works fine at 3.3 V.

### Step 1 – Remove the 5 V pin from the connector

Unpin the **5 V wire** from the HMI connector shown below, so that 5 V no longer
reaches the HMI board. Insulate the loose contact (e.g. with heat-shrink tubing) and
tuck it away safely – do not cut it, so the change can be reversed.

![HMI connector – remove the 5 V pin](images/hmi_connector_remove_5v_pin.jpg)

The unpinned 5 V contact, insulated with heat-shrink tubing:

![Removed 5 V pin, insulated](images/hmi_connector_5v_pin_insulated.jpg)

### Step 2 – Bridge 5 V to 3.3 V on the HMI board

On the HMI board, solder a short wire bridge from the **5 V pin** to the
**3.3 V pin**, as shown in the picture. The parts that used to be powered from 5 V
are now supplied with 3.3 V from the Nano ESP32.

![HMI board – solder bridge from 5 V to 3.3 V](images/hmi_board_bridge_5v_to_3v3.jpg)

The full pin assignment is listed in the
[README](https://github.com/marvhar/inbxx-smart-addon-esphome#hardware).

> [!CAUTION]
> The software monitoring does not replace a thermal cut-off in the heater supply
> (e.g. KSD9700 70 °C). Keep it installed.
