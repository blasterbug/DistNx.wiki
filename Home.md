# Dist-Nx

### About

Dist-Nx is a Arduino library to use [Dist-Nx sensors].

You need  [Arduino I2C master library] to use the library because the Wire 
library issued with the Arduino IDE does not support the whole 
I2C protocol, for instance *repeat start*.  
Distance registers provide Distance information in millimeters.  
Voltage registers provide the raw voltage in milli-volts.   
The library tries to respect [Arduino library guidelines].

### Features

- [x] LSB distance (long distance)
- [x] LSB voltage
- [x] MSB distance (medium distance)
- [x] MSD voltage
- [x] ADPA mode
- [x] Get sensors data
- [x] Switch off/on sensor
- [x] Connect to an I2C customized Address
- [x] Change I2C address
- [ ] Calibration
- [ ] Data point measures

### Installation (Unix like systems)

Open a terminal and run :
```bash
$ cd <UserDirectory>/Arduino/libraries
$ git clone https://github.com/blasterbug/Dist-Nx.git
```

Or if you prefer, download the zip (of the last release) and directly unzip it in the `Arduino/libraries` folder.   
Now after (re)starting the Arduino IDE you should see Dist-Nx in Arduino 
libraries menu. Two exemples are provided with the library.   
Get more details on [Arduino libraries installation guide].

### Example

Here is an exemple of the minimal code to use the sensor. The programme display
every second the measured long distance.

```arduino
// import libraries
#include <I2C.h>
#include <DistNx.h>

// sensor object
DistNx sensor;
// store distance
int distance;

void setup()
{
  // start serial communication
  Serial.begin( 9600 );
  // join I2C bus
  I2c.begin();
}

void loop()
{
  // get long distance
  sensor.longDistance( &distance );
  // display distance
  Serial.print( F("long distance = ") );
  Serial.println( distance );
  // wait 1 second
  delay( 1000 );
}
```

[Dist-Nx sensors]: http://www.mindsensors.com/index.php?module=pagemaster&PAGE_user_op=view_page&PAGE_id=73
[Arduino library guidelines]: https://www.arduino.cc/en/Hacking/LibraryTutorial
[Arduino I2C master library]: http://dsscircuits.com/articles/arduino-i2c-master-library
[Arduino libraries installation guide]: https://www.arduino.cc/en/Reference/APIStyleGuide

