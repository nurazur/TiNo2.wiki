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
---
Hier ist die **kurze, technische, englische Übersetzung** der drei gelieferten Textblöcke.

---

# **Hardware Architecture**

TiNo boards are designed to be as simple as possible:

* powered directly from a 3V battery
* AVR microcontroller
* RFM69HCW or RFM95 RF module (HopeRF)
* PCB footprints for SHTC3 and SHT4x
* connector options for any I²C sensor
* battery holder
* UPDI pin for flashing
* FTDI adapter header, 1×6 pin
* various GPIOs depending on board, configurable for analog/digital events (e.g., button press)
* status LED
* optional SMA connector on some boards (external antenna)
* each board matched to a specific enclosure, but usable elsewhere

---

# **IDE Setup**

1. Install MegaCoreX
2. Install TiNo2 libraries

## Installing MegaCoreX via Boards Manager (recommended)

* Start Arduino IDE
* Open **File → Preferences**
* Under **Additional Boards Manager URLs**, add:

  ```
  https://mcudude.github.io/MegaCoreX/package_MCUdude_MegaCoreX_index.json
  ```
* Separate multiple URLs with a comma
* Open **Tools → Board → Boards Manager…**
* Wait for platform list to load
* Find **[MegaCoreX](https://github.com/MCUdude/MegaCoreX)**, click it
* Click **Install**
* Close the Boards Manager when finished

## Manual MegaCoreX installation (alternative)

* Open the [MegaCoreX](https://github.com/MCUdude/MegaCoreX) page
* Download ZIP via **Code → Download ZIP**
* Extract the ZIP
* In your sketch folder, create a **hardware** directory if it doesn’t exist
* Move the extracted folder into **hardware**
* Start Arduino IDE; a new **MegaCoreX** category appears in the Boards menu

## Installing the TiNo2 package

* Start Arduino IDE
* Open **File → Preferences**
* Add this URL under **Additional Boards Manager URLs**:

  ```
  https://raw.githubusercontent.com/nurazur/TiNo2/master/package_nurazur_TiNo2_index.json
  ```
* Separate multiple URLs with commas
* Open **Tools → Board → Boards Manager…**
* Wait for platform list to load
* Find **nurazur TiNo2 Boards**, click it
* Click **Install** (installs RF protocol libraries)
* Close Boards Manager when done

---

# **Receiver (Gateway)**

The gateway is compiled for a 16 MHz board.
Select the board **“TiNo2 receiver”** under **TiNo2-megaavr** in the Arduino IDE.
This is the default bootloader-based variant.
To flash without an existing bootloader, select **“TiNo2 (ATmega4808)”**, which exposes parameters such as *Bootloader Yes/No*.

For advanced configurations, the board **MegaCoreX → 4808** may be used, but many settings are irrelevant or harmful for TiNo—use with caution.

Power users may use **avrdude** directly from the command line to read fuses, erase/flash EEPROM, or flash compiled *.hex* files without using the Arduino IDE.

---

# **Sender (Node)**

The sensor node is compiled for a 1 MHz or 4 MHz board.
Select **“TiNo2 Sender Standard Config”** under **TiNo2-megaavr**.
The board menu then offers parameters such as:

* internal clock 1 MHz / 4 MHz
* Bootloader Yes / No

---

# **Install Additional Libraries**

The following libraries are **mandatory** in addition to the TiNo board package:

- HTU21D : [https://github.com/enjoyneering/HTU21D](https://github.com/enjoyneering/HTU21D)
- BME280 : [https://www.github.com/finitespace/BME280](https://www.github.com/finitespace/BME280)
- MAX31865 : [https://github.com/olewolf/arduino-max31865](https://github.com/olewolf/arduino-max31865)
- SHT3x, SHTC3, SHT4x : [https://github.com/Sensirion/arduino-sht](https://github.com/Sensirion/arduino-sht)

**optionale** libraries, when required:
- DS18B20 :
- Onewire Fork [https://github.com/nurazur/OneWire](https://github.com/nurazur/OneWire)
- Dallas temperature [https://github.com/milesburton/Arduino-Temperature-Control-Library](https://github.com/milesburton/Arduino-Temperature-Control-Library)
- MAX31855 : [https://github.com/RobTillaart/MAX31855_RT](https://github.com/RobTillaart/MAX31855_RT)
- MAX31856 : [https://wiki.cnc.xyz/MAX31856](https://wiki.cnc.xyz/MAX31856)

The OneWire library is currently incompatible with modern AVRs; a fixed version is available in my GitHub repository.
These libraries are not included in the TiNo package by design, so they remain usable for non-TiNo projects.

# **Compiling and Flashing Firmware**
A UPDI programmer is required, at least initially.

Two flashing methods:

Direct flashing:
The programmer writes the compiled sketch directly to flash; required each time you upload a new sketch.

Bootloader-based flashing:
A bootloader is flashed once in the lifetime of the Tino2.
After reset, the bootloader checks whether a new sketch should be loaded; if yes, it receives it via UART and writes it to flash; otherwise it starts the existing sketch.
Unlike earlier versions, TiNo2 does not require manual fuse programming. fuses are set automatically on each flash operation.
Bootloader flashing is optional, but recommended because it removes the need for a programmer for uploading sketches.

Anyone building TiNo2 boards needs a UPDI programmer, e.g. ATMEL ICE (fully featured but expensive).
A cheaper alternative is the serialUPDI programmer, which can be assembled for <2 EUR.

All TiNo2 units I supply already include a bootloader, so no programmer is required for them.

### Flashing with FTDI / USB-Serial Adapter

One-time procedure when starting the board for the first time:

* Connect the programmer to the board’s UPDI pin.
* If using **serialUPDI**: select **Tools → Programmer → serialUPDI (230400 baud)**.
* Otherwise select your preferred programmer.
* Set the programmer’s COM port under **Tools → Port**.
* Select the setup depending on the application: “Sender” or “Receiver”. Choose the **no-bootloader** option.
* Click **Tools → Burn Bootloader**. The board is now configured with the selected parameters and the bootloader is flashed.

Normal flashing:

* Select the COM port of the serial interface: **Tools → Port**.
* Click **Sketch → Upload**. The sketch is compiled and flashed.

### Flashing with ISP Adapter and Programmer

* Connect the programmer to the board’s UPDI pin.
* Select the setup depending on the application: “Sender” or “Receiver”. Choose the **no-bootloader** option.
* Select your programmer.
* Set the programmer’s COM port under **Tools → Port**.
* In the Arduino IDE, click **Sketch → Upload using Programmer**. The sketch compiles (warnings may appear but can be ignored) and the binary is uploaded to the board.

---

## Configuring Nodes

After flashing, nodes and gateways are **not** ready for operation.
The EEPROM must first be filled with valid data (“calibrated”).

### Python Tool `tino2cal.py`

At startup, the TiNo reads the EEPROM. Since the data is encrypted, it decrypts it and checks the checksum.

If the checksum matches:

* The TiNo sends **"CAL?"** over the serial port. If a `'y'` is received within 250 ms, it enters calibration mode.
  If no answer arrives, it sends **"timeout"** as a debug message. This is normal and only visible when connected directly via a terminal program (e.g., minicom, TeraTerm).

If the checksum does **not** match:

* The TiNo enters calibration mode immediately.

Because serial port names vary across systems, the tool provides a command-line option for selecting the port.
Baud rates: **57600** for sender nodes, **230400** for gateways.
The same configuration tool works for both.

**Important:**
`tino2cal` was developed and tested with Python 3.7 but remains compatible with Python 2.7.

Python tools for TiNo (v1) and TiNo2 (v2+) are **not** compatible.
TiNo v1 firmware must be configured with the v1 tool; TiNo2 firmware with `tino2cal`.

When `tino2cal` starts, it opens the serial port.
On FTDI adapters with a DTR line, this causes the TiNo to reset.
If the adapter has no DTR line, reset the TiNo manually by briefly grounding the DTR pin.
The tool then waits for "CAL?" and sends `'y'` if needed to force calibration mode.

Once the tool reports that calibration mode is active, you must enter the password.
This password matches the *KEY* parameter in the source code. The same KEY is used to encrypt RF packets.
The EEPROM is encrypted to prevent unauthorized reconfiguration (and misuse) if a device is stolen.

Entering the password:

* Use the password stored in `tino2cal`: type `pwd<Enter>`
* Or enter it manually (must match the compiled-in password): `pw,<password><Enter>`

After the tool returns **"Pass OK"**, configuration can begin. The skript operates like a terminal program.
The following table lists the possible command options:
| Kommando | Beschreibung  |                                                                  
|:-------|:--------------|
|`exit` | terminate program
|`help`  or `?` | print this help text
|`c` | measure ADC and store in EEPROM.
|`copy` or `cp` | copy file content to EEPROM. syntax: cp, <filename>
|`cs`| verify checksum.
|`fe` | receive 10 packets from external source, calculate mean and store in EEPROM
|`g` or `get` | store eeprom content to file. Syntax: `g(et),<filename>`
|`ls`| List all EEPROM configuration parameters.
|`la`| List all definitions of receiver actions
|`m` | measure the battery voltage (considers calibration data)
|`quit` | exit tino2cal
|`read`  or `r` | read from EEPROM. Syntax: `r(ead),<addr>`
|`ri`| read 16 bit integer from EEPROM. Syntax: `ri(ead),<addr>`
|`rf`| read float from EEPROM. Syntax: `ri(ead),<addr>`
|`s` | request checksum update and store in EEPROM.
|`t` | send a test RF packet
|`to`| start sending radio OOK signal
|`ts`| put radio into sleep mode
|`vddcal` | calibrate VCC measurement. Syntax: `v(ddcal),<VCC at device in mV>`
|`write` or `w` |  write value to to EEPROM.  Syntax: `w(rite),<addr>,<value>`
|`wf` | write float value to EEPROM. Syntax: `wf,<addr>,<value>`
|`wl` | write long int value to to EEPROM.  Syntax: `wl,<addr>,<value>`, value format can be hex
|`wu` | write unsigned int value to EEPROM. Syntax: `wu,<addr>,<value>`
|`x` | exit calibration mode, data are copied to eeeprom and continue with loop()
