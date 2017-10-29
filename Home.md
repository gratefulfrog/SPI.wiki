# Release 11.x.y serial and spi
Release 11.x offers both serial and spi comms between Master and Slave.  

Release 10.x features are all maintained.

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

