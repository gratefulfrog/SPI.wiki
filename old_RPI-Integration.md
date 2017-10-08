# RPI now saves data to csv files on disk, this is how it works
## RPI master
In previous versions, the RPI polled the AEM board and the replies were then displayed on the screen as they came back from the AEM Board.

Now, instead of displaying, the results are sent to an instance of the FileMgr class. 
* Board ID and initial timestamp are used as config parameters for the file manager. The board id is incorporated into the data file name and reception of the timestamp is used to write the time of day into the file name. Once both of these have been received, a csv file is created and the column headers are written to it.
* timeValStruct_t structs are stored in a vector until all the board's sensors have provided data. Once a full set of data is available, they are decoded and written as  single line records in the csv file.
* All the csv files are written to the directory `./DATA`

The master code was not really modified, the file manager was integrated, an instance is created in the `App` class instance, and its methods are called in the `App::processReply` methods via function pointer dereference. The use of function pointers is not really necessary, but I like it !

## AEM slave
The AEM Slave is unchanged, apart from the loop timing which has to be refined depending on the frequency at which the rpi can poll. This is controlled by `BOARD_SLAVE_LOOP_ITERATIONS` in `config.h`, currently set to (2500).


# Issues
We ran into some issues while trying to make an RPI master speak with a MEGA slave...

## Timing
Timing seems to be ultra critical. I've not been able to get the rpi<->mega to work without tons of errors.

I'm now working on UNO<->Mega to get a working system before re-porting to rpi.

## Struct packing
Structs may be packed differently on the 2 platforms. For example:

    typedef uint32_t timeStamp_t; 
    typedef float   ADC_value_t; 
    typedef uint8_t ADCCID_t;   
    
    typedef struct timeValStruct_t {
      ADCCID_t      aidcid;
      timeStamp_t   t;
      ADC_value_t   v;
    };
has size 9 on the MEGA and size 12 on the RPI !

This is fixed by the  `__attribute__((__packed__))`

    typedef struct timeValStruct_t {
      ADCCID_t      aidcid;
      timeStamp_t   t;
      ADC_value_t   v;
    }__attribute__((__packed__));

has size 9 on both platforms!

## Endian
This would seem to be ok! It is **little** endian.

## Jumper wire failure and Bad connections
This is never ending...