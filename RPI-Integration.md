# Issues
As we try to make an RPI master speak with a MEGA slave we have run into some issues...

## Struct packing
Structs may be packed differently on the 2 platforms. For example:

    struct dataStruct{`
      char a,b,c;`
      int16_t i;`

has size 5 on the MEGA and size 6 on the RPI !
But 

    struct dataStruct{`
      char a,b,c,d;`
      int16_t i;`

has size 6 on both platforms!

## Endian
This would seem to be ok!