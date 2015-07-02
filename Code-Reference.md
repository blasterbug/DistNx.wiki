# Code Reference

Find here the callable functions and macros defined in the header file.

## Detailed Description

DIST-Nx class to encapsulate sensor behaviour.


### Constructor & Destructor Documentation

##### `DistNx()` 	

Create a new sensor object with the dafult I2C address (`0x1`)


##### `DistNx( const uint8_t address )`

Use a new distance sensor with a custom I2C address.

###### Parameters
`address` custom I2C address for the sensor.


### Member Function Documentation

##### `String deviceId()`

Get device ID

###### Returns
Device ID in a String.


##### `void disableAdpa()`

Disable ADPA mode.   
See [[About ADPA|internal-ref]].


##### 'void enableAdpa()`

Enable ADPA mode.   
See [[About ADPA|internal-ref]].

##### `int longDistance()`	

Get long distance from DIST-Nx.   
Longue distance values from 30 to 140 cm with highest precision in zone 40 cm to 90 cm for V2 and 30 cm to 100 cm for V3.

###### Returns
Long distance in millimeters.

##### `int longVoltage()` 	

Get long distance voltage from DIST-Nx.

###### Returns
Voltage for long distance in millivolts. 

##### `int mediumDistance()`

Get medium distance from DIST-Nx.   
Medium distance values from 10 to 80 cm with highest precision in zone 10 cm to 40 cm for V2 and 10 cm to 40 cm for V3.

###### Returns
Medium distance in millimeters. 

##### `int mediumVoltage()`

Ask for medium distance voltage from DIST-Nx.

###### Returns
Voltage for medium distance in millivolts.

##### `void setAddress( const uint8_t new_address )`

Set a custom I2C address for the sensor.   
**Be carefuul !** This new address is effective immediately. Please note down your address carefully for future reference.

###### Parameters
`new_address`is the new I2C address for the sensor.

I2C addresses are 7 bits long. So you can set addresses from `0x1` (1) to `0x7F` (7). `0x0` is reserved to I2C master (the Arduino ).

##### `String softwareVersion()` 	

Get software version in a String.

###### Returns
Software version in a String.

##### `void switchOff()`

Switch off DIST-Nx sensor.

##### `void switchOn()`

Switch on DIST-Nx sensor (by default, the sensor is on).  You should wait 40ms after energized the sensor.

##### `String vendorId()` 	

Get Vendor ID in a String.

###### Returns
Vendor ID in a String.
