# Code Reference

Find here the callable functions and macros defined in the header file.

## Function Documentation

##### Constructors

###### `DistNx()`
Create an new distance sensor object with the default I2C address (0x1).

###### `DistNx( const uint8_t address)`
Create an new distance sensor object with a custom I2C address.   
`adress` the current I2C address for the sensor.

#####  `void switchOn()`
Switch on DIST-Nx sensor. By default, the sensor is on. You should wait at least 40ms after that.

#####  `void switchOff()`
Switch off DIST-Nx.

#####  `void disableAdpa()`
Set ADPA mode off. By default the ADPA mode is off.

#####  `void enableAdpa()`
Set ADPA mode on.

##### `void setAddress( const uint8_t new_address)`
Set a custom I2C address for the sensor.    
Be careful ! You should write somewhere the new I2C address.    
`new_address` is the new I2C address for the sensor. I2C addresses are 7 bits long. So you can set addresses from `0x1` (1) to `0x7F` (7). `0x0` is reserved to I2C master (the Arduino ).
 
#####  `String softwareVersion()`
Get software version in a String.

#####  `String vendorId()`
Get Vendor ID in a String.

#####  `String deviceId()`
Get device ID in a String.

#####  `int longDistance()`
Get long distance (in millimetres) from DIST-Nx. Long distance values from 30 to 140 cm (with highest precision in zone 40 cm to 90 cm for V2 and 30 cm to 100 cm for V3).  

#####  `int mediumDistance()`
Get medium distance (in millimetres) from DIST-Nx. Medium distance values from 10 to 80 cm (with highest precision in zone 10 cm to 40 cm for V2 and 10 cm to 40 cm for V3). 

#####  `int longVoltage()`
Get long distance voltage from DIST-Nx (in millivolts).

#####  `int mediumVoltage()`
Get medium distance voltage from DIST-Nx (in millivolts).