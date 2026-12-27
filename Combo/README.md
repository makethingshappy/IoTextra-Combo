This folder covers versions 3-03 and 3-04. Version 3-04 includes minor revisions over v3-03; hardware QR code references v3-03.

<!-- OVERVIEW_START -->
> **2 Analog Inputs (ADS1115) + 2 SPDT Relays - IoTextra Combo**
>
> 2 differential analog inputs (16-bit ADS1115) + 2 SPDT relays · up to 10A at 125VAC, 5A at 250VAC / 30VDC · GPIO and/or I²C
>
> Voltage: ±0.5V · ±5V · ±10V · 0–0.5V · 0–5V · 0–10V
>
> Current: 0–20mA · 4–20mA · ±20mA · 0–40mA
>
> HOST and Qwiic connectors · 47×56 mm · 5 VDC supply
>
> Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32
>
> DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>
>
> IoTextra Combo combines two differential analog inputs and two SPDT relays on one board. The analog channels use a 16-bit ADS1115 delta-sigma ADC from Texas Instruments with a built-in programmable gain amplifier; each channel is configured for voltage (0–0.5 V, 0–5 V, 0–10 V, ±0.5 V, ±5 V, ±10 V) or current (0–20 mA, 4–20 mA, ±20 mA, 0–40 mA), at up to 860 SPS shared by both channels. The signal path is fully differential, filtered before and after TLV333 zero-drift op-amps, referenced to a REF3425 precision source and powered by a dedicated TPS62173 analog supply. The SPDT (1 Form C) relays, Panasonic ALQ105, Omron G5Q-14, HF33F/005-ZS3 or TE PE014005, switch up to 10 A at 125 VAC or 5 A at 250 VAC / 30 VDC depending on the relay model, with 4000 Vrms coil-to-contact isolation and a status LED per relay. Relays are controlled via AP0–AP1 on the HOST connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once; the ADC is read over I²C. Two precision grades, STD and Lite, differ only in the tolerance of the passive components. 5 V supply with reverse polarity protection.
>
> Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.
>
> Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-combo/tree/main/Combo">Open Hardware</a>
>
> Hardware license: <a href="https://github.com/makethingshappy/iotextra-combo/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
<!-- OVERVIEW_END -->
<!-- docs-sync:badges -->
[![Node-RED](https://img.shields.io/badge/Node--RED-8f0000)](#software) [![MQTT](https://img.shields.io/badge/MQTT-0c447c)](#software) [![Blynk](https://img.shields.io/badge/Blynk-007a4a)](#software) [![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)](#software) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)](#software)

<!-- PRODUCT_START -->
## Buy IoTextra Combo

[IoTextra Combo at makethingshappy.io](https://makethingshappy.io/products/iotextra-combo)
<!-- PRODUCT_END -->

<!-- SYNERGY_START -->
## Hardware Synergy

🔌 **Standalone:** Relay control is available through the HOST connector, or via the I²C bus using the onboard I/O expander. Analog readings are available via the I²C bus.

🧠 **Smart:** An IoTsmart module is inserted into the HOST connector. Analog data, relay control, and the 5V module supply are provided through HOST, powered from the IoTsmart module.<br>
*Exception: SKU 040601304822, 040601304322, 040601304812, 040601304722, 040601304312 can be installed only with a spacer (Height Extender) or via a cable connection.*

🏗 **Mezzanine:** The module is installed into an IoTbase carrier board. Analog data, relay control, and the 5V module supply are provided through HOST.<br>
*Exception: SKU 040601304822, 040601304322, 040601304812, 040601304722, 040601304312 can be installed only with a spacer (Height Extender) or via a cable connection.*
<!-- SYNERGY_END -->

<!-- SOFTWARE_START -->
## Software

![Node-RED](https://img.shields.io/badge/Node--RED-8f0000)
- [IoTextra Combo Node-RED example flow](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/combo_board_flow.json)

![MQTT](https://img.shields.io/badge/MQTT-0c447c)
- [IoTextra Combo MQTT example (Node-RED flow)](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/combo_board_flow.json)

![Blynk](https://img.shields.io/badge/Blynk-007a4a)
- [IoTextra Combo Node-RED + Blynk example flow](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/combo_board_flow_with_blynk.json)

![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)
- [IoTextra Combo Tasmota template for IoTsmart ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_ESP32-S3.md#iotextra-combo)
- [IoTextra Combo Tasmota template for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_XIAO_XIAO-ESP32-S3.md#iotextra-combo)
- [IoTextra Combo Tasmota template for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTbase_Nano.md#iotextra-combo)
- [IoTextra Combo Tasmota template for IoTbase Feather + Adafruit ESP32-C6 Feather](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTbase_Feather.md#iotextra-combo)

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)
- [IoTextra Combo ESPHome config for IoTsmart ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_ESP32-S3/iotextra-combo-v3-04-iotsmart-esp32s3-v2-01-gpio.yaml)
- [IoTextra Combo ESPHome config for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_XIAO_XIAO-ESP32-S3/iotextra-combo-v3-04-iotsmart-xiao-v2-01-xiao-esp32s3-gpio.yaml)
- [IoTextra Combo ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-combo-v3-04-iotbase-pico-v3-05-pico-w-gpio.yaml)
- [IoTextra Combo ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-combo-v3-04-iotbase-pico-v3-06-pico-w-gpio.yaml)
- [IoTextra Combo ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-combo-v3-04-iotbase-pico-v3-05-pico2-w-gpio.yaml)
- [IoTextra Combo ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-combo-v3-04-iotbase-pico-v3-06-pico2-w-gpio.yaml)
- [IoTextra Combo ESPHome config for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_NANO_Waveshare-ESP32-S3-NANO/iotextra-combo-v3-04-iotbase-nano-v3-06-ws-esp32s3-nano-gpio.yaml)
<!-- SOFTWARE_END -->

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
