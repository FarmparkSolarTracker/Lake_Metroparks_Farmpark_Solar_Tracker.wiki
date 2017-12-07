The schematic can be found [here](https://github.com/FarmparkSolarTracker/Lake_Metroparks_Farmpark_Solar_Tracker/blob/master/KiCad/schematic.pdf). 

## Sections
Processing: There is an Arudino Nano that is used for control.  
Interfacing: The sensor and motors are connected to the board at these points.  
Motor Drivers: This section is used for controlling the motors.  
Power: This section provides power to the board coming in at 48V. This section also clarifies how that voltage is stepped down to 5V.   
RS-485/Modbus: This section describes the electronic hardware needed for effective communication with the kiosk joystick. To facilitate this, this section contains an isolated 5V power source, generated from the 48V given to the board.