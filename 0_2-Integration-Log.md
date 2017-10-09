# Running the code
1. load the Arduino project onto the AEM board
1. start a serial montior
1. cd to the directory SPI/RPI/Python/Integration_full
1. ```$ mdkir DATA```
1. execute  ```$ ./main.py s_init_t s_payload_t```
1. look at the file ```DATA`/data.csv``

To restart, be sure to reset the AEM board, FIRST!!

# Source code to be integrated
I've been using [AEM/masterAndSlave/](https://github.com/gratefulfrog/SPI/tree/master/AEM/masterAndSlave) directory as the source from which to import the old slave files.

# Current Integration
This uses the updated state model, which seems to work without errors.
 
https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/Integration_full

# TimeStamper
2017 10 08: This is done

# Board
## GUID
2017 10 09: This is done using the true guid value, i.e. accessing the real chip.

# All the rest...
Done!


