# Connect DIST-Nx and Arduino

The communication is based on I2C bus, so you have to connect them with a wire but 
such wires does not exist. Make your own RJ12 wire, it's easy.
Here there is some help to do so.

![NXT cutted off wire](http://blasterbug.github.io/Camduino/NXT_black_wire.png "NXT cutted off wire")

NXT uses RJ12 wires made like this :

 - white : analog
 - black : ground
 - red : ground
 - green : 4.3V
 - yellow : I2C clock line (SCL)
 - blue : I2C data line (SDA)

Connect the red or the black wire to Arduino ground pin, the yellow to a SCL pin 
and the blue one to a SDA pin.

The Analog wire is not use with the DIST-Nx sensors.