# Code Reference

Find here the callable functions and macros defined in the header file.

## Function Documentation

##### Constructors

###### `DistNx()`
Create an new distance sensor object with the default I2C address (0x1).

###### `DistNx( uint8_t address)`
Create an new distance sensor object with a custom I2C address.   
`adress` the current I2C address for the sensor.

#####  `void switchOn()`
Switch on DIST-Nx sensor. By default, the sensor is on. You should wait at least 40ms after that.

#####  `void switchOff_distnx()`
Switch off DIST-Nx.

#####  `void disableAdpa()`
Set ADPA mode off. By default the ADPA mode is off.

#####  `void enableAdpa()`
Set ADPA mode on.
 
#####  `void softwareVersion( char* sv )`
Get software version.
`sv` is Software version, should at least be 9 char long.

#####  `void vendorId( char* vendor_id )`
Get Vendor ID. 
`vendor_id` is the Vendor ID, should at least be 9 char long.

#####  `void deviceId( char* device_id )`
Get device ID.
`device_id` is the device ID, should at least be 9 char long.

#####  `void longDistance( int* distance )`
Ask for long distance from DIST-Nx. Longue distance values from 30 to 140 cm (with highest precision in zone 40 cm to 90 cm for V2 and 30 cm to 100 cm for V3).  
`distance` is the measured  long distance.

#####  `void mediumDistance( int* distance )`
Get medium distance from DIST-Nx. Longue distance values from 10 to 80 cm (with highest precision in zone 10 cm to 40 cm for V2 and 10 cm to 40 cm for V3).  
`distance` is the measured  medium distance.

#####  `void longVoltage( int* measure )`
get for long voltage from DIST-Nx.  
`measure` is the voltage for long distance.

#####  `void mediumVoltage( int* measure )`
Ask for medium voltage from DIST-Nx.  
`measure` is the voltage for medium distance.  

## Macros Documentation

 - `DIST_CMD_ENERGIZED     0x45`
 - `DIST_CMD_DEENERGIZED   0x44`
 - `DIST_CMD_ADPA_ON       0x4E`
 - `DIST_CMD_ADPA_OFF      0x4F`
 - `DIST_REG_VERSION       0x00`
 - `DIST_REG_VENDORID      0x08`
 - `DIST_REG_DEVICEID      0x10`
 - `DIST_REG_CMD           0x41`
 - `DIST_REG_DIST_LSB      0x42`
 - `DIST_REG_DIST_MSB      0x43`
 - `DIST_REG_VOLT_LSB      0x44`
 - `DIST_REG_VOLT_MSB      0x45`
 - `DIST_REG_MODULE_TYPE   0x50`
 - `DIST_REG_NUM_POINTS    0x51`
 - `DIST_REG_DIST_MIN_LSB  0x52`
 - `DIST_REG_DIST_MIN_MSB  0x53`
 - `DIST_REG_DIST_MAX_LSB  0x54`
 - `DIST_REG_DIST_MAX_MSB  0x55`
 - `DIST_REG_VOLT1_LSB     0x56`
 - `DIST_REG_VOLT1_MSB     0x57`
 - `DIST_REG_DIST1_LSB     0x58`
 - `DIST_REG_DIST1_MSB     0x59`
 - `DIST_DEFAULT_ADDR 0x01`