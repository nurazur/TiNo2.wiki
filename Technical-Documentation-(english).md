## Contents

* [[Project Description](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#project-description-tino2)](#project-description-tino2)
* [[Concept](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#concept)](#concept)
* [[How It Works](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#how-it-works)](#how-it-works)
* [[IDE Setup](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#ide-setup)](#ide-setup)
* [[Firmware Build & Flash](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#firmware-build--flash)](#firmware-build--flash)
* [[Node Configuration](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#node-configuration)](#node-configuration)
* [[Replication](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#replication)](#replication)
* [[Electronics](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#electronics)](#electronics)
* [[PCBs](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#pcbs)](#pcbs)
* [[Mechanics](https://chatgpt.com/c/692878d4-64d4-832b-afa2-f1c023a20d20#mechanics)](#mechanics) (Enclosure)

## Project Description TiNo2

The RF system is a star-shaped network and consists of transmitters (sensors), actuators (receivers triggering actions), and a gateway (receiver logging the data).
A TiNo2 sensor performs periodic measurements (e.g., temperature) and sends the result via a short RF “pulse” to the gateway. The gateway processes the frame and stores data in a database for further cloud evaluation.
The TiNo2 sensor can also perform monitoring functions (e.g., door-open detection).

This is the second generation of the [[TiNo](https://github.com/nurazur/TiNo)](https://github.com/nurazur/TiNo) project. The ATmega328P is replaced by a modern AVR. First step: ATmega4808 with several improvements; second step: AVR64DD32 (pin-compatible).

## Concept

### Minimal cost

Current lowest-cost option: AVR64DD28 + RFM69HCW.
No LDOs or DC-DC converters needed; all modules run directly from a 3V CR2032, CR2450, or 3V 1/2AA cell.
Indoor enclosure: simple low-cost PVC case (not stylish).

### Minimal size

Due to RF frequency, size cannot be reduced arbitrarily without performance loss.
Boards around 35×50 mm work well in 868 MHz ISM; acceptable in 433 MHz as well.

### Minimal power consumption

Full use of MCU low-power features, optimized RF parameters, optimized power supply, low-power sensors.

### Maximum battery life

Battery life depends on four factors:

1. Battery: built-in CR2032 holder (~200 mAh usable).
2. TX pulse energy: pulse duration and power optimized; ~20% lower than original TiNo.
3. Sleep current: modern AVRs draw ~2 µA with or without crystal. External RTC crystal only needed for precise intervals.
4. Pulse rate: at 1 pulse/min, TX dominates; at 1 pulse/hour, sleep dominates.

Typical temp/humidity sensor sending every 30 min: CR2032 lasts ~5 years.
Details: see blog link.

### Maximum range

Compared to TiNo, TiNo2 has an optional internal antenna (may be directional and detuned by nearby objects).
Wire antenna supported as alternative.

### Maximum security

Protocol is encrypted. Key cannot be read once memory is locked.
Rolling code prevents replay attacks.

### Simplicity

As simple as possible, only as complex as required. Still improving.

#### Plug-and-Play firmware

Arduino IDE Board Manager module available.

#### Simple hardware

(See hardware section)

## How It Works

A TiNo sensor periodically measures and transmits a frame to a gateway.
The gateway is typically another TiNo configured as receiver, connected via UART to a Raspberry Pi.
The gateway receives and decodes frames, forwards valid data to the Pi, and optionally sends ACKs.
The gateway-to-Pi protocol is simple but can be replaced by any standard.
TiNos can also react to external signals (e.g., door contacts).

A Python script on the Pi processes frames and writes them to a database; a web app can visualize them (not part of TiNo project).

To establish an RF link: one TiNo configured as sensor, one as gateway.

### Hardware Architecture

TiNo boards are minimal:

* powered directly from 3V battery
* AVR MCU
* RFM69HCW or RFM95 RF module
* footprints for SHTC3 / SHT4x sensors
* I2C expansion header
* battery holder
* UPDI programming pin
* FTDI 1×6 header
* GPIOs for analog/digital events (buttons, etc.)
* status LED
* optional SMA connector on some boards
* each board designed for a specific enclosure, but usable elsewhere

### Software Architecture

(Flow diagram in original)

---

Wenn du willst, kann ich den Text noch weiter kürzen (telegrammstil) oder technischer machen.