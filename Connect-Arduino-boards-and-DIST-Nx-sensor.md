# Connect Lego Mindstorms devices to Arduino boards

The communication between NXT and his sensors is based on I2C (also named TWI) bus. To use Mindstorms sensor with Arduino boards you have to connect them with a wire but such wires does not exist. Make your own RJ12 _Mindstorms devices to Arduino_ wire, it's easy.
Here there is some help to do so.

![NXT clipped off wire](http://blasterbug.github.io/Camduino/NXT_black_wire.png "NXT clipped off wire")

NXT uses RJ12 wires made like this :

-	white : analog
-	black : ground
-	red : ground
-	green : 4.3V
-	yellow : I2C clock line (`SCL`)
-	blue : I2C data line (`SDA`)

Connect the red and the black wire to Arduino ground pin, the yellow to a SCL pin 
and the blue one to a SDA pin. On Arduino boards this pins are clearly identified.

As a reference the table below shows where I2C pins are located on various Arduino boards. 

Board           |   I2C / TWI pins
--------------- | --------------------
Uno, Ethernet   |	A4 (SDA), A5 (SCL)
Mega2560        |   20 (SDA), 21 (SCL)
Leonardo        |   2 (SDA), 3 (SCL)
Due             |   20 (SDA), 21 (SCL), SDA1, SCL1

Some devices use analog inputs to be controlled like motors. So if you only use I2C devices, connecting analog wire to your Arduino boards is not necessary.