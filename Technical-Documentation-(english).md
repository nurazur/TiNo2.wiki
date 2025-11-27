## Contents

* [Project Description](#project-description-tino2)
* [Concept](#concept)
* [How It Works](#how-it-works)
* [IDE Setup](#ide-setup)
* [Firmware Build & Flash](#firmware-build--flash)
* [Node Configuration](#node-configuration)
* [Replication](#replication)
* [Electronics](#electronics)
* [PCBs](#pcbs)
* [Mechanics](#mechanics) (Enclosure)

## Project Description TiNo2

The RF system is a star-shaped network and consists of transmitters (sensors), actuators (receivers triggering actions), and a gateway (receiver logging the data).
A TiNo2 sensor performs periodic measurements (e.g., temperature) and sends the result via a short RF “pulse” to the gateway. The gateway processes the frame and stores data in a database for further cloud evaluation.
The TiNo2 sensor can also perform monitoring functions (e.g., door-open detection).

This is the second generation of the [TiNo](https://github.com/nurazur/TiNo) project. The ATmega328P is replaced by a modern AVR. First step: ATmega4808 with several improvements; second step: AVR64DD32 (pin-compatible).

## Concept

### Minimal cost

Current lowest-cost option: AVR64DD28 + RFM69HCW.
No LDOs or DC-DC converters needed; all modules run directly from a 3V CR2032, CR2450, or 3V 1/2AA cell.
Indoor enclosure: simple low-cost PVC case (not stylish).

### Minimal size

Due to RF frequency, size cannot be reduced arbitrarily without performance loss.
Boards around 35×50 mm work perfectly in 868 MHz ISM; performance is acceptable in 433 MHz as well.

### Minimal power consumption

Full use of MCU low-power features, optimized RF parameters, optimized power supply, low-power sensors.

### Maximum battery life

Battery life depends on four factors:

1. Battery: built-in CR2032 holder (~200 mAh usable).
2. TX pulse energy: pulse duration and power optimized; ~20% lower than original TiNo.
3. Sleep current: modern AVRs draw ~2 µA with or without crystal. External RTC crystal only needed for precise intervals.
4. Pulse rate: at 1 pulse/min, TX current dominates; at 1 pulse/hour, sleep current dominates.

Typical temp/humidity sensor sending every 30 min: CR2032 lasts ~5 years.
Details: see blog link.

### Maximum range

Compared to TiNo, TiNo2 has an optimized internal antenna (may be slightly directional and detuned by nearby objects).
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

![TiNo HP Anschlüsse Oberseite](https://github.com/nurazur/TiNo2/blob/master/Pics/V3C_Top_labels.jpg)
![TiNo HP Anschlüsse Unterseite](https://github.com/nurazur/TiNo2/blob/master/Pics/V3C_bottom_labels.jpg)
### Software Architecture
![TiNo Sensor Software Architektur](https://github.com/nurazur/TiNo/blob/master/sw_flow.jpg)

Hier ist die **knappe technische englische Übersetzung** – stichpunktartig, minimal formuliert:

---

### Hardware Architecture

The TiNo boards are kept as simple as possible:

* powered directly from a 3V battery
* AVR microcontroller
* RFM69HCW or RFM95 module (HopeRF)
* PCB footprints for SHTC3 and SHT4x
* connector options for any I2C sensor
* battery holder
* UPDI pin for flashing
* FTDI adapter header (1×6)
* several GPIOs (depending on board) for analog/digital events (e.g., button press)
* status LED
* optional SMA connector on some boards (external antenna)
* each board designed for a specific enclosure, but usable elsewhere

---

## Arduino IDE Setup

1. Install MegaCoreX
2. Install TiNo2 libraries

### Installing MegaCoreX via Boards Manager (standard method)

* Start the Arduino IDE.
* Open **File → Preferences**.
* In **Additional Boards Manager URLs**, add:

  ```
  https://mcudude.github.io/MegaCoreX/package_MCUdude_MegaCoreX_index.json
  ```
* Separate multiple URLs with commas.
* Open **Tools → Board → Boards Manager…**
* Wait for platform list to update.
* Search for **MegaCoreX** and select it.
* Click **Install**.
* After installation, close the **Boards Manager** window.

