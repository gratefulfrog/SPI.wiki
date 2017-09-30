# SPI0

Today, I managed to make a Python3 master ```spi0.py```.
It can be found at RPI/Python/SPI0:
* spi0.py : the python master code
* Slave2650 : the Arduino MEGA slave code 
* video: https://youtu.be/lYt-IBde0pk

It needs to run on the RPI. as
```
$ ./spi0.py
or
$ ./spi0.py arg 
```
The use of an argument will set it to run sending ints, otherwise it will be alphabetical characters.

The output will be of the form:
```
Send Count : [sent, received]
```
For example:
```
12  : ['a', 'Z']
13  : ['b', 'a']
14  : ['c', 'b']
```

What it demonstrates:
* Python can handle SPI on the RPI
* the AEM board works perfectly in this application,
* RPI CPU gets very hot while running this application!

# Config
```
Color  : Function : RPI pin (SPI0)  : Smartscope
Yellow : SS       : 24              : D0         NOTE: RPI SPI0-CS1 is  RPI Pin 26
White  : SCK      : 23              : D1
Blue   : MISO     : 21              : D3
Orange : MOSI     : 19              : D2
```

