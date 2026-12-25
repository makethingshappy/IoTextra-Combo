# 2 Analog Inputs (ADS1115) + 2 SPDT Relays - IoTextra Combo

2 differential analog inputs (16-bit ADS1115) + 2 SPDT relays · up to 10A at 125VAC, 5A at 250VAC / 30VDC · GPIO and/or I²C

Voltage: ±0.5V · ±5V · ±10V · 0–0.5V · 0–5V · 0–10V

Current: 0–20mA · 4–20mA · ±20mA · 0–40mA

HOST and Qwiic connectors · 47×56 mm · 5 VDC supply

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra Combo combines two differential analog inputs and two SPDT relays on one board. The analog channels use a 16-bit ADS1115 delta-sigma ADC from Texas Instruments with a built-in programmable gain amplifier; each channel is configured for voltage (0–0.5 V, 0–5 V, 0–10 V, ±0.5 V, ±5 V, ±10 V) or current (0–20 mA, 4–20 mA, ±20 mA, 0–40 mA), at up to 860 SPS shared by both channels. The signal path is fully differential, filtered before and after TLV333 zero-drift op-amps, referenced to a REF3425 precision source and powered by a dedicated TPS62173 analog supply. The SPDT (1 Form C) relays, Panasonic ALQ105, Omron G5Q-14, HF33F/005-ZS3 or TE PE014005, switch up to 10 A at 125 VAC or 5 A at 250 VAC / 30 VDC depending on the relay model, with 4000 Vrms coil-to-contact isolation and a status LED per relay. Relays are controlled via AP0–AP1 on the HOST connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once; the ADC is read over I²C. Two precision grades, STD and Lite, differ only in the tolerance of the passive components. 5 V supply with reverse polarity protection.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-combo/tree/main/Combo">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-combo/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
