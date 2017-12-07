The software folder can be found [here](https://github.com/FarmparkSolarTracker/Lake_Metroparks_Farmpark_Solar_Tracker/tree/master/Software/solar_tracker). 

The Arduino file can be found [here]. 

### About Software

The software for this project is written using the Arduino IDE, which can be found [here](https://www.arduino.cc/en/Main/Software).

This code is responsible for controlling the position of the solar panel, based on either the position of the sun or a joystick override.

To control the system over Modbus, the default Slave ID of the device is 212 (can be a value between 1 and 247). Additionally, the following registers are available to access:   

 
* SENSOR_AZ_IREG: Located at address 1001, this read-only register contains the current data about the azimuth orientation.   
* SENSOR_EL_IREG: Located at address 1111, this read-only register contains the current data about the elevation of the panel.  
* OVERRIDE_HREG: Located at address 111, this register is used to command an override direction to the panel (i.e. from a joystick). A value of 00000000 corresponds to no movement, 00000001 corresponds to moving east, 00000010 to west, 00000100 to up, and 00001000 to down.  Please note that all eight values must be given.


### Libraries

You will need the following libraries for Arduino:  
[This](https://github.com/wnourse05/Modbus-Slave) library is used so that the Arduino is able to communicate with the host kiosk.  
[This](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library) library handles the communication between the Arduino and the I<sup>2</sup>C Pulse Width Modulation (PWM) Expander.  