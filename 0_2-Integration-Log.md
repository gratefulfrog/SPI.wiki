# Current Integration
This uses the updated flag based state model, which seems to work without errors.
 
https://github.com/gratefulfrog/SPI/tree/master/RPI/Python/App

# Running the code
1. On PC, load the Arduino project onto the AEM board
1. start a serial monitior
1. on RPI, cd to the directory SPI/RPI/Python/App
1. execute  ```$ ./run.bsh```
1. look at the files ```DATA/*.csv```

To restart, be sure to reset the AEM board, FIRST!!

# TimeStamper
2017 10 08: This is done

# Board
## GUID
2017 10 09: This is done using the true guid value, i.e. accessing the real chip.

# All the rest...
Done!

# Multiple SPI Devices on RPI
Implemented 2017 10 11

# Old Source code to be integrated
I used [AEM/masterAndSlave/](https://github.com/gratefulfrog/SPI/tree/master/AEM/masterAndSlave) directory as the source from which to import the old slave files.

