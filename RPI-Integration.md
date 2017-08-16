# Issues
As we try to make an RPI master speak with a MEGA slave we have run into some issues...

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
This would seem to be ok!

## Jumper wire failure and Bad connections
This is never ending...