This folder covers versions 3-03 and 3-04. Version 3-04 includes minor revisions over v3-03; hardware QR code references v3-03.

<!-- OVERVIEW_START -->
> **2 Analog Inputs (ADS1115) + 2 SPDT Relays - IoTextra Combo**
>
> 2 differential analog inputs (16-bit ADS1115) + 2 SPDT relays · 10A · 250VAC / 30VDC · GPIO and/or I²C
>
> Voltage: ±0.5V · ±5V · ±10V · 0–0.5V · 0–5V · 0–10V
>
> Current: 0–20mA · 4–20mA · ±20mA · 0–40mA
>
> Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32
>
> DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available — <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>
>
> HOST and Qwiic connectors · 47×56 mm · 5 VDC supply · compatible with IoTsmart and IoTbase · Open Hardware
<!-- OVERVIEW_END -->
![software](6-logo.svg)
## Hardware Synergy

🔌 **Standalone:** Relay control is available through the HOST connector, or via the I²C bus using the onboard I/O expander. Analog readings are available via the I²C bus.

🧠 **Smart:** An IoTsmart module is inserted vertically into the HOST connector. Analog data, relay control, and the 5V module supply are provided through HOST, powered from the IoTsmart module.<br>
*Exception: with IoTsmart v.2.xx (V-HOST connector), SKU 040601304312, 040601304322, 040601304722, 040601304812, 040601304822 can be installed only with a spacer (Height Extender) or via a cable connection.*

🏗 **Mezzanine:** The module is installed into an IoTbase carrier board. Analog data, relay control, and the 5V module supply are provided through HOST.<br>
*Exception: SKU 040601304312, 040601304322, 040601304722, 040601304812, 040601304822 can be installed only with a spacer (Height Extender) or via a cable connection.*

## SKU
See [SKU.md](../SKU.md)
## Version history
| Version | Notes |
|---|---|
| 3.04 | Minor revisions over v3-03; hardware QR code references v3-03 |
| 3.03 | Separated AGND for ADC · Lite option introduced |
| 3.02 | Initial GitHub release |
