# Another Day, Another Way

After realizing that we had USB serial connection available as an alternative to SPI, I imagined an experimental architecture that would allow for some tests.

The idea is that there is no longer a Master polling for data and Slave responding, but the 'Slave' simply sends a constant stream of data to the 'Master'. I use the same terms because we are familiar with them.

# Config
The Serial port is configured at 2M Baud. Faster speeds are off spec so they were not experimented.


# C++ Slave 
The slave [MsgMgr class](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/Old/OSC_SLIP_TESTS/Arduino_OscSlip_00/MsgMgr.h) provides a ```send(u8u32f_struct *t)``` method which encapsulates the conversion of the struct into an OSC message and transmission via SLIP-serial.

A very simple hand-shake is used to get the Slave to start when the Master is ready.

A delay between sends is needed to allow the Master to keep up. The length of this delay is currently considered to be 500 micro-seconds. The time to sense, convert the data to SLIP-OSC and send over serial is at least this long and is thus penalizing if it is applied at each sense action, rather than in a batch at queue dump.

That's all there is on the Slave side.

## Python3 Master
Here I was exploring unknown ground.

Currently, only ```import serial````is needed.

Then, brute force and massive ignorance were used to produce some working code in [asyncosc.py](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/Old/OSC_SLIP_TESTS/PythonSlip/asyncosc.py) that was good enough for benchmarking.

First, the following modules were installed with ```pip```:
* sudo python3 -m pip install pyserial_asyncio
* sudo python3 -m pip install python-osc

That allowed some quick experimentation.



# Results

Full functional code resides [here](https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/serialApp).

As of release v11, we have fully functional serial comms, with independent threads serving each port, and 4 writer threads writing data to csv files. 

Using a direct "Sense and Send" strategy, the average time between sensing is: 10231 µs. This is the absolute maximum speed that the AEM board and USB dongle can produce. The time lost is in sending the serial bits. There are no calls to any 'delay' functions to slow it down. The Master can keep up with this speed.

Using a "Sense, Enqueue, then Dump" strategy, the average time between sensing is: 5988 µs (which theoretically is the same as SPI timing). There is a 500 µs delay in during the repetitive serial sends to allow the Master to keep up, but this does not enter into the computation of the average, since the 'holes' between sensing sequence will be filtered out during data analysis.
