#  The issue is not on the AEM board per se, it seems!
Slave2650_b and Slave2650_c demonstrate that errors can occur even on the Iteaduino, depending on many things. 

What appears is that the slave does not detect the **SPI Transfer Complete** event. This is both in the case of interrupts and simply active waiting on ```while(!(SPSR & (1<<SPIF)));```

So what could cause the non detection of the end of transfer? Is it the transition of the SS to HIGH that gets missed somehow?

## Analysis
With some more work, I have been able to reproduce erroneous results on the Iteaduino as well.

After much exploration, the state of thought today is:
* Errors occur when the slave does not detect a SPI transfer complete event. Reasons for this may be:
    * slave is busy doing something else and cannot detect the end of transfer
    * either the ISR is running, so a new interrupt of the same kind is lost, 
    * or in the case of loop polling, the poll for end of transfer returns true because it is a previous transfer that has ended, i.e. the slave loop goes faster than the master loop for querying the slave.
    * a wiring/connector issue!
* wire length and number of connections seem to be a factor in the errors - reducing the number of connections has considerably reduced the number of errors, but AEM is never as good as the Iteaduino, it seems. 
* it would seem that the AEM connectors are less reliable than the Iteaduino connectors?

Which brings us to the question of what to do?
* It seems that it will be impossible to ensure perfect comms. The error is that the slave may send the same byte twice in a row and thus get screwed up if it had to send a sequence of bytes, eg. suppose it has to send 3 bytes
    * byte 0
    * byte 1
    * byte 1 (again, oops)
    * byte 2
    * but the master will not know that byte 1 was sent twice and will see:
    * byte 0
    * byte 1
    * byte 2 (a copy of byte 1)
* the master cannot know that a byte has been sent twice, so after receiving the expected number of bytes, it must send a reset command to the slave. The response to the reset must be an ACK_RESET to know that both master and slave are in synch, again. At least that way, every struct starts out synchronized, and only some few will be erroneous...

## Statistical Results
### AEM Results 
* With interrupts on slave (Slave2650_b):
    * Nb Sends  :  50 082 004 (50 million)
    * Nb Errors :  10
    * percent   :  1.996725210916081e-05

* Without interrupts on slave, no loop delay (Slave2650_c):
    * Nb Sends  :  50 078 939 (50 million)
    * Nb Errors :  12
    * percent   :  2.396216900681542e-05

### Iteaduino Results 
* With interrupts on slave (Slave2650_b):
    * 5V logic:
        * Nb Sends  :  5 049 149
        * Nb Errors :  0
        * percent   :  0.
    * 3.3V Logic:
        * Nb Sends  :  5 106 485
        * Nb Errors :  0
        * percent   :  0.0
* Without interrupts on slave, no loop delay (Slave2650_c):
    * 5V logic:
        * Nb Sends  :  5 059 091
        * Nb Errors :  0
        * percent   :  0.0
    * 3.3V Logic:
        * Nb Sends  :  5 284 112
        * Nb Errors :  0
        * percent   :  0.0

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

# SPI0a
This example was non-demonstrative of the SPI issue on the AEM board.

