# Overview
We've observed the problem as being bad connections or something wiring related on the AEM board. This does not occur on the Iteaduino with the same wiring.

This is detailed [here.](https://github.com/gratefulfrog/SPI/wiki/RPI-Python-SPI)

There is no way to improve the physical connectors of the AEM board.  

So we have implemented [error correction in SPI comms.](https://github.com/gratefulfrog/SPI/wiki/SPI-Error-Correction)

Here's a [video](https://youtu.be/9aOa0n2DyDQ) of it working, transfering floats!

The implementation works in both the [interrupt](https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/SPI1/Slave2650_b1) and [polling](https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/SPI1/Slave2650_c1) strategies with a [Python master.](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/SPI1/spi1a.py)
# AEM Results 
With interrupts on slave (Slave2650_b1):
* Nb Sends  :  5 097 860
* Nb Errors :  0
* percent   :  0.0

Without interrupts on slave, no loop delay (Slave2650_c1):
* Nb Sends  :  5 036 291
* Nb Errors :  0
* percent   :  0.0