<html>
<body>

# Choosing a New Microcontroller
<p>The ATmega328P was no longer available. A new, available MCU was needed.<br>
I first looked at a clone, the LGT8F328. It tries to imitate the ATmega328P, but even the pinout doesn’t match existing layouts.<br>
The chip is clearly optimized for speed, not for low-power operation, making it unsuitable for my project.</p>
<p><strong>Requirements:</strong></p>

- Same or better specs than ATmega328P (e.g., power consumption)
- Larger flash memory for features like a LoRaWAN node
- Arduino IDE support
- Low cost
- Package suitable for makers (no BGA)
- Readily available

<p>I chose the megaAVR 0-Series.</p>
<h1>Technical Parameters</h1>
<h2>General</h2>
<p>The ATmega4808 is comparable to the ATmega328P, with several useful improvements.</p>
<ul>
<li>
A major improvement is SRAM: 4 kB on the ATmega3208 and 6 kB on the ATmega4808. The ATmega328P only had 2 kB, which I already reached with the original TiNo.
</li>
<li>
Power consumption appears similar to the ATmega328P; both seem close to physical limits.
</li>
<li>
EEPROM dropped to 256 bytes (plus 64 bytes “Userrow”). That hurts, since I stored a large table modeling the 32 MHz crystal drift of the RFM module.
</li>
<li>
Unfortunately, the ADC still has only 10 bits. This is fine for battery monitoring, but 12-bit would be better. Microchip did add a 12-bit ADC in the newer AVR-DD series.
</li>
</ul>
<p>The new MCU also includes</p>
<ul>
<li>
the Event System
</li>
<li>
configurable logic (CCL)
</li>
<li>
and CIP (Core Independent Peripherals).
</li>
</ul>
<p>These blocks operate independently once configured.<br>
Example: blinking an LED while the CPU sleeps.<br>
For TiNo2 I currently don’t see a direct use, but e.g. counting anemometer pulses and waking the CPU periodically could be possible.</p>
<h2>Power Consumption</h2>
<p>The datasheet numbers of the ATmega4808 don’t match my measurements. The datasheet likely shows production-test limits with an unprogrammed MCU.<br>
I measure current using a test sketch, internal oscillator active, running an endless loop.</p>

Clock [MHz] | Measured @3.3V [mA] | Datasheet
-- | -- | --
1 | 0.91 |  
4 | 2.17 |  
5 | 2.70 | 1.6
8 | 3.76 | 2.6
10 | 4.72 | 3.2
16 | 6.62 |  
20 | 7.44 |  

<p>In the TiNo2, currents are slightly higher due to active peripherals and code.</p>
<h1>Arduino IDE Support</h1>
ATmega4808, 3208, and 1608 are supported by <a href="https://github.com/MCUdude/MegaCoreX">MegacoreX</a>. 

<br>
There is also a core for “Arduino Nano Every,” which should work.<br>
Simple ATmega328P sketches typically run unchanged, but timers, sleep modes, interrupts, and ADC differ significantly.<br>
Thanks to Stefan Wagner (“Wagiminator”) for board designs and example code.
<h1>Sleep Modes</h1>
<p>MegaCoreX provides sleep mode support.<br>
The timer can run on the internal 32 kHz oscillator or an external 32.768 kHz crystal.<br>
In both modes I measure slightly below 2 µA sleep current on a TiNo2. This includes approximately 1µA sleep current of the RF module.</p>
<h1>RTC – Real Time Clock</h1>
<p>RTC and PIT (Periodic Interrupt Timer) provide an ideal mechanism to periodically wake the TiNo for measurements.<br>
Again, thanks to Stefan Wagner for sample code.</p>
<h1>ADC</h1>
<p>One ADC, 10-bit. Inputs and reference voltages are selectable, but not all pins are analog inputs.<br>
Internal reference options: 0.55V, 1.1V, 1.5V, 2.4V, 4.3V, or VCC.<br>
You can measure battery voltage using internal references (≈10 mV resolution).<br>
The temperature sensor is not useful; despite factory calibration it shows ±3°C deviation.</p>
<h1>Fuses</h1>
<p>Arduino IDE programs the fuses together with the bootloader.<br>
The most important fuse selects internal 16 MHz or 20 MHz oscillator.<br>
If set to 20 MHz, sketches can still run at 10 or 5 MHz using the clock divider.<br>
TiNo uses 16 MHz via fuse. Sender sketches compile for 4 or 1 MHz.</p>
<h1>System Clock</h1>
<p>The MCU uses an internal 16 or 20 MHz oscillator.<br>
Lower frequencies are achieved via clock division (IDE menu).<br>
Note: F_CPU is set at runtime in init() inside wiring.c.<br>
Unlike the ATmega328P, the ATmega4808 has no crystal oscillator. An external clock source requires a TCXO.<br>
TiNo2 uses the internal oscillator, fuse at 16 MHz. Receiver uses 16 MHz, sender 1 MHz. No fuse changes needed anymore.</p>
<h1>Pin Change Interrupts</h1>
<p>There are no dedicated external interrupts.<br>
Interrupts exist per port (8 pins per port).<br>
After a port interrupt, a flag register shows which pin triggered it.<br>
Edges can be configured only for Px2 and Px6 (“fully asynchronous pins”).<br>
Other pins must use BOTHEDGES (Arduino: CHANGE), otherwise the interrupt may not work.<br>
See datasheet 16.3.3.1 and footnote 2 in section 4.1.<br>
On the TiNo, fully asynchronous pins are only pins 10, 14, 18, 22.</p>
<h1>I2C, SPI and Sensor Libraries</h1>
<p>TiNo’s I2C libraries work unchanged on TiNo2.<br>
Unlike TiNo, TiNo2 will not include software I2C emulation.<br>
All libraries use “Wire,” which maps to the MegaCoreX TWI interface.</p>
<h1>Choosing a New Humidity Sensor</h1>
<p>SHT21, HTU21D, and SHT31 are aging.<br>
Sensirion’s SHTC3 is a low-cost, low-power replacement with similar specs to SHT21.<br>
The new SHT40/41/43/45 series is also interesting, but DFN4 packages are tiny.<br>
TiNo2 supports SHTC3 or SHT4x footprints.</p>
<h1>Serial Port</h1>
<p>ATmega4808 has a fractional baud rate generator.<br>
This enables high baud rates even at low CPU frequencies.<br>
At 1 MHz, I use 57600 baud reliably (the maximum according to the datasheet).<br>
On the ATmega328P, I had to tune the oscillator for stable 4800 baud.<br>
A major improvement, though temperature testing is pending.</p>
<h1>Bootloader and Programmer</h1>
<p>MegaCoreX provides Optiboot bootloaders.<br>
I tested three UPDI programmers; all work well:</p>
<ol>
<li>
<p><strong>JTAG2UPDI</strong><br>
Arduino Pro Mini running ElTangas’ sketch.<br>
Needs 8 MHz clock and 57600 baud. Tricky → not recommended for beginners.</p>
</li>
<li>
<p><strong>SerialUPDI</strong><br>
Modified USB-Serial adapter with RX connected to TX via Schottky diode.<br>
Works immediately, even at high baud rates.<br>
Very cheap (&lt;1 EUR) and reliable; supported by Arduino IDE.</p>
</li>
<li>
<p><strong>Atmel ICE</strong><br>
Programmer/debugger (~100 EUR). Worth it if using Microchip Studio and debugging.<br>
(Side note: frequent debugging makes you lazy. I almost never use it.)</p>
</li>
</ol>
<h1>Arduino IDE Settings</h1>
<p>Install MegaCoreX.</p>
<p><strong>Board Manager → MegaCoreX</strong></p>
<ul>
<li>
<p>Board: ATmega4808</p>
</li>
<li>
<p>Clock: internal 1 MHz or internal 4 MHz</p>
</li>
<li>
<p>BOD: disabled (only for bootloader programming)</p>
</li>
<li>
<p>EEPROM: retained (only for bootloader programming)</p>
</li>
<li>
<p>Pinout: 32-pin standard</p>
</li>
<li>
<p>Reset pin: Reset (only for bootloader programming)</p>
</li>
<li>
<p>Bootloader: Optiboot (UART0 default pins)</p>
</li>
</ul>
<p>Fuses are written when the bootloader is programmed.</p>
<hr>
<p>Wenn du möchtest, kann ich dir den Text auch <strong>kürzer</strong>, <strong>noch technischer</strong>, oder <strong>für ein Datenblatt/README optimiert</strong> formulieren.</p></body></html><!--EndFragment-->
</body>
</html>