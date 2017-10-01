# SPI0a
This example was non-demonstrative of the SPI issue on the AEM board.

# SPI0b Demonstrates the AEM SPI issue

Today, I managed to make a Python3 master ```spi0b.py``` that demonstrates the AEM failure.
It can be found at RPI/Python/SPI0:
* spi0b.py : the python master code
* Slave2650_b : the Arduino MEGA slave code 
* Oscilloscope Screenshot showing correct operation on Itraduino: ![Image of Scope](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/SPI0/GoodValuesOnScopeImage.png)

It needs to run on the RPI as
```
$ ./spi0b.py
```

The output will be of the form:
```
Send Count : [sent, received]
```
For example:
```
10000 : [0, 0]
20000 : [1, 255]
```
## What it does
In this code, the RPI Master sends a byte value to the Slave and simultaneously reads the slave's repsonse to the previous send. 
The Slave waits for the _SPI Serial Transfer Complete Interrupt_, (SPI_STC_vect), then reads the SPDR and replaces its values with 255 - SPDR. That means that the [send, response] pairs should look like this:
 ```
[0, <meaningless value]
[1, 255]
[2, 254]
[3, 253]
etc.
```
This works perfectly on the IDTEADUINO with the following parameters (shown in scope screenshot):
```
clock frequency: 1000000, i.e.  1MHz
delay after last clock pulse before letting SS go High: 2 uSec
```

Automatic value checking is implemented so that the program is not slowed by on screen display.

However, every 10,000 sends, the screen displays the send count and last send, receive pair, to show activity.

# What Happens on the AEM board
After testing many different clock speeds and delay values, I discovered that the AEM board does not always receive the _SPI Serial Transfer Complete Interrupt_.

This is demonstrated by the values at failure:
```
[0, <meaningless value]
[1, 255]
[2, 254]
[3, 2]
FAIL !
```
As can bee seen, the failed value received is simply the previously sent value. That means that the AEM board did not detect the interrupt. 

However, this failure is not systematic. It only occurs from time to time. I do not know what to conclude from this.

# What it demonstrates:
* Python can handle SPI on the RPI
* the AEM board fails in this application,
* RPI CPU gets very hot while running this application!

# Config
```
Color  : Function : RPI pin (SPI0)  : Smartscope
Yellow : SS       : 24              : D0         NOTE: RPI SPI0-CS1 is  RPI Pin 26
White  : SCK      : 23              : D1
Blue   : MISO     : 21              : D3
Orange : MOSI     : 19              : D2
```
