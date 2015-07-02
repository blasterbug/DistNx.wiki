# Connect NXT and Arduino

The communication is based on I2C bus, so you have to connect them with a wire but 
such wires does not exist. Make your own RJ12 *NXT to Arduino* wire, it's easy.
Here there is some help to do so.

![NXT cutted off wire](http://blasterbug.github.io/Camduino/NXT_black_wire.png "NXT cutted off wire")

NXT uses RJ12 wires made like this :

-	white : analog
-	black : ground
-	red : ground
-	green : 4.3V
-	yellow : I2C clock line
-	blue : I2C data line

Connect the red or the black wire to Arduino ground pin, the yellow to A5 pin 
and the blue one to A4.