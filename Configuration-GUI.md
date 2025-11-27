The GUI makes configuring and setting up a TiNo2 significantly easier, more understandable, clearer, and faster.


<img width="1024" height="723" alt="image" src="https://github.com/user-attachments/assets/49c2c189-f10d-48b7-a131-7d3d1d3f2b44" />

## Connecting

<img width="332" height="86" alt="image" src="https://github.com/user-attachments/assets/6dda2f15-75e7-47ec-8942-7d09dcc200c2" />

* Port: select the port
* Config/Monitor: `Config`= Calibration Mode, `Monitor`= operate, show node output in terminal window
* Connect/Disconnect
* Baud: select Baud rate. For convenience, 'Receiver' and 'Sender' select standard TiNo2 Baud rates.


## EEPROM Commands

<img width="252" height="89" alt="image" src="https://github.com/user-attachments/assets/67d0b337-dcd4-4f9f-8e13-60b1289d5c32" />

* Load<-Eeprom: corresponds to command `ls`, get all configuration parameters from the node and list them on the right side of the window.
* Save Eeprom:  corresponds to command `x`, save parameters to Eeprom and continue with normal operation 
* Checksum:     corresponds to command `s`, calculate checksum
* Copy->Eeprom: copy all configuration parameters from GUI to device. 

## Battery Voltage Calibration
for precise Battery Voltage measureements during operation, the supply voltage must be known at the time of calibration. This voltage must be stored, in mV units, in the fiel `VCCatCAL`
