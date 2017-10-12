# Release 10.0 has arrived!
At last we have come to a **Fully Functional Release** !

This comprises
* RPI python3 code that implements the Master Functionality:
    * creating and managing data files
    * creating and managing data file writing threads
    * managing SPI communication with the Slave AEM board(s)
    * displaying heartbeat messages to the terminal
    * exiting cleanly on ctrl-C
    * a bash script wrapping the python code call ```./run.bsh```
* AEM C++ code that implements the Save Functionality:
    * managing all data acquisition from the boards ADCs,
    * managing SPI communications with the Master
    * displaying information and heartbeat messages to the Serial Monitor
    * flashing heartbeat on the 2 AEM board LEDs

# Operation
1. Connect the AEM board(s) to the RPI and **note which SPI channel or channels are used!**
1. On the RPI, cd to the directory ```SPI/RPI/Python/App``` 
1. in the RPI python file ```commsMgr.py``` set the variable ```devices``` to the slave select channel or channels. the valid values are: ```[0], [1], [0,1]``` meaning "channel 0", "channel 1", "both channels 0 and 1"
1. (optional) connect the AEM board to a PC and display a Serial Monitor for the correct serial device. This will provide informative feedback about the state of the AEM board, but it is not required.
1. RESET THE AEM BOARD before the next step !!!!!! Particularly important if a data acquisition run was made before the last restart of the AEM Board.
1. On the RPI, run the command ```./run.bsh``` and data acquisition will begin. The DATA directory will be created if not already present, and data files will be written. CSV data files are named with embedded board GUID, ADC_ID, Channel_ID, and start_time (for sync purposes).
1. Stop data acquisition by typing ctrl-C and waiting (up to 1 minute) for all the threads to exit. There should be a clean exit.