# Release version 14.x.y serial and SAMD with single SPI line
The I2c library has been changed to the official Arduino Wire library and tested successfully in  [SerialSlave2560_wire](https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/serialApp/SerialSlave2560_wire). Updates resulting from these tests were back-ported to the SAMD version.

A preliminary SAMD version has been deployed in the [serialAppSAMD](https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/serialAppSAMD). This will have to be validated when the SAMD versions of the AEM boards are available.

Threading has been updated to use daemon threads and thus simplify exiting.

The AEMmailer has become a thread as well.

# High Speed transfer using the Arduino Zero
Some testing has shown that the superior speed of the Arduino Zero allows us to use a "Sense and Send" strategy without penalty compared to the "Sense, enqueue, dump" strategy which was necessary on the Atmel-2560 based boards.

The test code, available [here](https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/Tests/USB/serialApp), produced speeds of 2M samples in 12 minutes. This is 5 times faster than the 1h03 on the Atmel-2560 using queueing.

Another advantage of the sense and send strategy is the constant time intervals between samples, thus enabling easy FFT analysis of the data!

# Release 13.x.y with KX122 Integration
And with that, all the sensors on the board have been integrated and are operational!

This addition made me reduce the size of the on-board queue from 750 to 700 data structures. 

Only the pure serial implementation is maintained. Both the osc and the SPI versions have been abandoned (yes, all that work, months and months, for nothing... but _who's idea was it_ to use SPI for inter system communications?)
## Execution
1. Compile and upload [SerialSlave2560_ADXL345_KX122](https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/serialApp/SerialSlave2560_ADXL345_KX122)
1. be sure that mail.csv file is present in the serialApp directory
1. from the serialApp directory, execute
   ```$ ./run /dev/ttyUSB0 /dev/ttyUSB1 ...```

# Configuring the ADC and Accelerometer channels
The file ```SerialSlave2560_ADXL345_KX122/config.h``` allows to select how many channels per adc or accelerometer are queried. By setting the values to N, only the first N channels will be queried. For the ADC, max value is 8, for the accelerometers the max value is 3.
```
#define BOARD_BOARD_1_ADC_0_NB_CHANNELS  (8)    /*!< max = 8; nb of adcs channels for board one adc zero   AD7689  */
#define BOARD_BOARD_1_ADC_1_NB_CHANNELS  (8)    /*!< max = 8; nb of adcs channels for board one adc one    AD7689  */
#define BOARD_BOARD_1_ADC_2_NB_CHANNELS  (3)    /*!< max = 3; nb of adcs channels for board one adc two    ADXL345 */
#define BOARD_BOARD_1_ADC_3_NB_CHANNELS  (3)    /*!< max = 3; nb of adcs channels for board one adc three  KX122   */
#define BOARD_BOARD_1_ADC_4_NB_CHANNELS  (3)    /*!< max = 3; nb of adcs channels for board one adc four   KX122   */
```

## Notes
* Master tested with python 3.5.3
* requires the following non-std python library modules
    * pyserial  (not serial!)
* Slave requires
    * [SparkFun ADXL345 Arduino library](https://cdn.sparkfun.com/assets/learn_tutorials/5/4/8/SparkFun_ADXL345_Arduino_Library.zip) #include <SparkFun_ADXL345.h>
* mail.csv format:

SenderGmail | , | ToList
------------|---|-------
theSenderEmail@gmail.com | , | someone@somewhere.com
 <nothing here>          | , | someoneElse@somewhere.com
 <nothing here>          | , | someoneElseElse@somewhere.com

etc.
* Why not dump the entire queue to the serial port?
    * because the serial port is a ring buffer of length 16 or 64 and since the reading end can only read so fast, no matter what strategy is used, the buffer will eventually overflow and data will be lost...
    * this was extensively experimented in ```/Tests/serialAppDumpVersion```

# Release 12.x.y with ADXL345 Integration
The 3 axis accelerometer is integrated, despite it using SPI Data Mode 3 ...

# Release 11.x.y serial and spi
Release 11.x offers both OSC based and pure serial in addition to spi comms between Master and Slave.  
Release 10.x features are all maintained.

## Pure Serial 
![Activity Diagram](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/serialApp/DOC/Activities.svg)

The most promising implementation is the pure serial version. (Check code documentation [here](https://gratefulfrog.github.io/SPI/RPI/Python/serialApp/DOC/Dox/html/index.html))

The pure serial Slave uses the well known _Sense, Enqueue, Dump_ strategy. During the dump phase, indicated by the AEM LEDs, the sensed value structs are streamed to the Master at 1M Baud, with a delay of 1 millisecond between individual sends. This would appear to be the best speed possible with the current hardware.

The pure serial Master makes use of threads to maximize the speed at which it can handle incoming messages. When it is started, a Master thread starts. This is used to create Serial server threads and Writer Threads. For each serial port used, a ReaderThread is created. This thread will in turn create an instance of SerialServer to serve data streaming in on the port. A helper thread, called a ReadInputThread is created by the server. The server will read the incoming data in blocks of 100 structs and place them on a threadsafe queue from which the ReadInputThread will read. After some initial processing, the formatted data will be put on the queue which is read by the writers.  It is the writers that take the data, create csv files as needed, and write csv rows to those files. 

This strategy adds no overhead to the data exchanged, and does not consume memory either.

Initial experiments seem to indicate that it is approximately twice as fast at the SPI version. This could be explained by the SPI encoding system which halves the system throughput.

## OSC Serial
This is essentially the same as the pure serial except that the OSC messaging overhead is applied on both sides of the serial port, and SLIP encoding is used for the actual data exchange. 

This has proven to be much slower than the pure serial version, but I have not explored why this is the case.  I did not implement the server helper thread on the OSC version so that it perhaps the bottleneck.

# Release 10.x.y 
At last we have come to a **Fully Functional Release** !

This comprises
* RPI python3 code that implements the Master Functionality:
    * creating and managing data files
    * creating and managing data file writing threads
    * managing SPI communication with the Slave AEM board(s)
    * displaying heartbeat messages to the terminal
    * monitoring queue size and when limit is reached, pausing to allow writer threads time to clear it
    * monitoring free disk space and exiting cleanly when limit is reached
    * notification by email of progress and specific events, email recipients can be configured during the execution,
    * exiting cleanly on ctrl-C
    * a bash script wrapping the python code call allowing for SS channel selection at run-time
* AEM C++ code that implements the Slave Functionality:
    * managing all data acquisition from the board's ADCs,
    * managing SPI communications with the Master
    * displaying information and heartbeat messages to the Serial Monitor
    * flashing heartbeat on the 2 AEM board LEDs as per currentState: 
        * Working     : LED1 
        * ReadyToSend : LED2 
        * Sending     : LED1 and LED2

# Operation
1. Connect the AEM board(s) to the RPI using the AEM aggregator. **Note which SPI channel or channels are used!**
1. On the RPI, cd to the directory ```SPI/RPI/Python/App``` 
1. (optional) connect the AEM board to a PC and display a Serial Monitor for the correct serial device. This will provide informative feedback about the state of the AEM board, but it is not required.
1. **RESET THE AEM BOARD** before the next step !!!!!! Particularly important if a data acquisition run was made before the last restart of the AEM Board.
1. On the RPI, run the command ```./run.bsh``` and data acquisition will begin on default SS channel (i.e. channel 0). it is also possible to select the channel as argument:
    * ```./run.bsh```     default channel is used (this is channel 0)
    * ```./run.bsh 0```   channel 0 is used (same result as previous)
    * ```./run.bsh 1```   channel 1 is used
    * ```./run.bsh 0 1``` channel 0 and channel 1 are both used, i.e. two AEM boards are connected!
1. The DATA directory will be created if not already present, and data files will be written. CSV data files are named with embedded board GUID, ADC_ID, Channel_ID, and start_time (for sync purposes).
1. Stop data acquisition by typing ctrl-C and waiting (may take 5 minutes or longer!) for all the threads to exit. There should be a clean exit.

# Stress Tests
I ran the 2 single-ADC boards non stop until there was no more disk space. This lasted 110640 seconds, which is 30 hours and 44 minutes total elapsed time!

Only 3 errors were observed:
* 2 were detected and rejected, 
* 1 got through, but did not disrupt processing.

