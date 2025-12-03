The GUI makes configuring and setting up a TiNo2 significantly easier, more understandable, clearer, and faster.


<img width="1024" height="723" alt="image" src="https://github.com/user-attachments/assets/49c2c189-f10d-48b7-a131-7d3d1d3f2b44" />

On the left side of the panel is a terminal-like window that shows the outputs from the TiNo2. On the right side is the list of all configuration parameters. Most paramters can be edited, a few are read-only. When a TiNo2 is connected in configuration mode, the configuration is automatically loaded from EEprom, decrypted and output to the GUI.

In addition to editing individual parameters, the configuration can also be loaded from a file or transferred from the GUI to a file.

## Connecting

<img width="332" height="86" alt="image" src="https://github.com/user-attachments/assets/6dda2f15-75e7-47ec-8942-7d09dcc200c2" />

* Port: select the port
* Config/Monitor: `Config`= Calibration Mode, `Monitor`= operate, show node output in terminal window
* Connect/Disconnect
* Baud: select Baud rate. For convenience, 'Receiver' and 'Sender' select standard TiNo2 Baud rates.


## EEPROM Commands

<img width="252" height="89" alt="image" src="https://github.com/user-attachments/assets/67d0b337-dcd4-4f9f-8e13-60b1289d5c32" />

* `Load<-Eeprom`: corresponds to command `a`, get all configuration parameters from the node and list them on the right side of the window.
* `Save Eeprom`:  corresponds to command `x`, save parameters to Eeprom and continue with normal operation 
* `Checksum`:     corresponds to command `s`, calculate checksum
* `Copy->Eeprom`: copy all configuration parameters from GUI to device. This overwrites all existing data on the device. 

## Battery Voltage Calibration
for precise Battery Voltage measureements during operation, the supply voltage must be known at the time of calibration. This voltage must be stored, in mV units, in the field `VCCatCAL`. Then, The reference ADC value must be measured and stored in the field `VCCADC_CAL`

<img width="227" height="47" alt="image" src="https://github.com/user-attachments/assets/8540e4c3-2326-4d97-ada1-c5c85e28e68a" />

* Vbatt Cal.   : Measure Vbatt ADC and store in device
* Vbatt Measure: Test Battery Voltage. The resolution of the measurement is approximately 10mV

## Raw Commands

<img width="189" height="43" alt="image" src="https://github.com/user-attachments/assets/4ddd5164-b1f3-4941-a5fe-3b45de047e2b" />

under certain circumstances it may be useful to send raw commands directly to the device. The command set is relatively small. Some commands work with arguments, where `<addr>` is the raw address of the item in the Configuration (RAM or EEPROM) and `<value>` is the value of that RAM or EEPROM cell. Arguments follow comma separated the command, no white space is accepted. 
| Command | Remark  |                                                                  
|:-------|:--------------|
|`c` | measure ADC and store in VCCADC_CAL parameter on device
|`cs`| verify **c**heck**s**um.
|`a`| List **a**ll configuration parameters. Output is diverted to the right GUI panel
|`m` | **m**easure the battery voltage (considers calibration data)
|`r` | **r**ead from device. Syntax: `r,<addr>`
|`ri`| **r**ead 16 bit **i**nteger from device. Syntax: `ri,<addr>`
|`rf`| **r**ead **f**loat from device. Syntax: `rf,<addr>`
|`s` | request checksum update and **s**tore in CHECKSUM parameter.
|`t` | send a **t**est RF packet
|`to`| start sending radio **O**OK signal
|`ts`| put radio into **s**leep mode
|`w` |  **w**rite value to to device.  Syntax: `w,<addr>,<value>`
|`wf` | **w**rite **f**loat value to device. Syntax: `wf,<addr>,<value>`
|`wi` | **w**rite 16-bit **i**nteger value to to device.  Syntax: `wi,<addr>,<value>`, value format can be hex
|`x` | e**x**it calibration mode, data are copied into Eeprom and continue with loop()


## Load and Save Files

<img width="218" height="47" alt="image" src="https://github.com/user-attachments/assets/a52ad191-dda1-4fb8-baa2-5be59a0aa9b9" />

Configuration files are plain text files with very simple syntax `PARAMETER = <value>` as shown in the picture below.

<img width="197" height="154" alt="image" src="https://github.com/user-attachments/assets/065b5ab7-1bee-44fa-95f2-c00a9051cf54" />

When opening a file, its content is not automatically transferred to the device. To transfer these data, the button `Copy->EEPROM` must be clicked.


## Sensorconfig
Click on the Label `SENSORCONFIG` opens a new Window as shown below. Since TiNo2 detects I2C Sensors automatically, the first 8 placeholders are ignored by the device. Keep them unchecked. Check those sensors that are physucally attached to the TiNo device to activate them.

<img width="238" height="364" alt="image" src="https://github.com/user-attachments/assets/55c71ab8-89a0-46aa-8614-f12048e4949f" />

| Sensor | Remark |
|:-------|:--------------|
|I2C_x | ignored. Keep unchecked
|DS18B20 | popular, ubiquitous Temperature Sensor. Its use is dicouraged, use a PT100 instead 
|MAX6675| popular yet obsolete K-type Thermocouple IC
|MAX31855| Thermocouple IC, successor of MAX6675
|MAX31856| versatile Thermocouple IC. Requires supply voltages at or above 3.0V
|MAX31865| PT100/PT1000 IC
|ADS1120| versatile ADC, currently implemented as a PT100
|BRIGHTNESS| refers to a LDR (Light Dependent Resistor)
|RESERVED| ignored. Keep unchecked

## Pin Change Interrupts (PCI)

<img width="326" height="236" alt="image" src="https://github.com/user-attachments/assets/8617fb87-9234-4559-ba51-b471c461a9c9" />

Pin Change Interrupts are external events that wake up the microprocessor and trigger a RF packet to be sent. 
Clicking on one of the PCIx labels opens a dialog window. Here the Pin number itself, its port configuration and its trigger condition are defined. 

* Checkbox enable PCIx: 
* GPIO Pin:             the GPIO Pin number (Arduino numbering)
* Mode:                 the Mode. External events are inputs, optionally can be pulled up by the MCP (approximately 30 kOhms)
* Trigger:              the trigger condition. This can be a FALLING edge from HIGH to LOW, a RISING edge from Low to HIGH or both, called CHANGE.
* GatewayID:            the target receiver to which the event packet will be sent. This is useful for remote controls using TiNo2.

## Flash Firmware
This button opens a simple Dialog window and allows to flash TiNo2 with a binary file. From the client side of view, this should only be required for critical updates. From the developper/maker point of view, it allows to easily flash multiple devices with a pre-compiled firmware.

prerequisites:
- The device to be flashed must have a bootloader. 
- if avrdude is installed on the system, its version must be greater or equal to 7.3. If it is not installed system-wide, it must be in the same directory as the GUI.
- the configuration file must be in the same directory as the GUI.

<img width="747" height="174" alt="image" src="https://github.com/user-attachments/assets/04d3fe27-2533-4772-9091-4030f92c7a46" />

* **Processor**: Select the processor of the TiNo2 Board. Standard TiNo2's have a ATmega4808 populated. There exist also versions with AVR64DD32 and AVR64DD28 MCU's.
* **Datei**:     Select the binary file. It must be in Intel-Hex Format and usually has the extension `.hex`
* **Start**:     To start the flash procedure, click this button.
* **Exit**:      Exit the flash procedure.

## Help
right mouse click on a Label opens a box with help text. Currently only German.

<img width="397" height="152" alt="image" src="https://github.com/user-attachments/assets/4804db5c-a46a-4ac5-ac99-e7035bd390d9" />







