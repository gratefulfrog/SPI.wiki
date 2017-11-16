# Multi Byte Query/Response
This sequence diagram shows what happens when the Master queries the Slave for a three byte response.  For a view of a simpler single-byte exchange see [this page](https://github.com/gratefulfrog/SPI/wiki/SPI-in-Detail).

In this example, the Master sends a 'Master Query Byte' which calls for 3 bytes in response. These bytes will be called 'Slave Response Byte 0, 1, 2'. The text below the sequence diagram explains the process.

![SPI Query Response 3 Bytes](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/OLD/spiApp_no_accelerometers/Dox/UML/SPI_Query_Response_3_Bytes.svg)

## From the Master's point of view
1. The Master sets the SS line LOW so that the Slave will begin listening for clock pulses,
1. The Master gives the Slave some time to react to the SS LOW, in the meanwhile. During this time, the Master loads the outgoing 'Query Byte' into the SPDR (SPI Data Register),
1. The Master pulses the CLK line 8 times. This exchanges 8 bits of data,
1. After the pulsing, the Master SPDR contains the content of the Slave SPDR prior to pulsing, Since this was the 1st transaction, the Slave could not respond with anything meaningful. The Master simply ignores the value that is now in the SPDR,
1. The Master allows a certain amount of time to pass. **This time must be long enough** to allow the Slave to prepare the response byte and load it into the Slave SPDR. During this time, the Master loads 'Master Call Byte 1' into the SPDR. This will allow the Slave to respond with its 'Byte 1',
1. The Master pulses the CLK 8 times.
1. At this point, the Master SPDR contains the Slave's response 'Byte 0' to the query byte previously transferred
 and can do something with it,
1. The Master again allows a certain amount of time to pass. During this time, the Master loads 'Master Call Byte 2' into the SPDR. This will allow the Slave to respond with its 'Byte 2',
1. The Master pulses the CLK 8 times.
1. At this point, the Master SPDR contains the Slave's response 'Byte 1' to the 'Call Byte 1' previously transferred
 and can do something with it,
1. The Master again allows a certain amount of time to pass. During this time, the Master loads 'Master Cancel Byte' into the SPDR. This will allow the Slave to respond with its 'Byte 2',
1. The Master pulses the CLK 8 times.
1. At this point, the Master SPDR contains the Slave's response 'Byte 2' to the 'Call Byte 2' previously transferred
 and can do something with it,
1. The Master allows a certain amount of time to pass so that the Slave can finish any processing. _Note: this is not really necessary at the end of the transfer sequence._
1. the Master sets SS HIGH to tell the Slave to stop listening for CLK pulses.

## From the Slave's point of view
1. The Slave sees the SS line go LOW and begins listening for clock pulses. _Note: The Slave does not know what to expect so cannot set the SPDR to anything meaningful._
1. The Slave counts 8 pulses of the CLK. This exchanges 8 bits of data.
1. After the pulsing, the Slave SPDR contains the content of the Master SPDR prior to pulsing. In this example, the Slave SPDR now contains the 'Master Query Byte' from the Master which calls for a 3 byte response.
1. After the SPDR has been fully updated, the Slave _"SPI Transaction Complete Interrupt"_ is fired. This tells the Slave that the incoming byte is ready for processing.
1. The Slave takes a certain amount of time to process the incoming byte. **This time must not be too long** because the Master will soon be pulsing the CLK and the response byte must be ready and loaded into the Slave SPDR before the pulsing begins. **It is critical that the Slave loads the SPDR before the pulsing begins** 
1. The Slave loads the response byte into the SPDR.
1. The Slave counts 8 pulses of the CLK. This exchanges 8 bits of data.
1. After the pulsing, the Slave SPDR contains 'Master Call Byte 1'.
1. After the SPDR has been fully updated, the Slave _"SPI Transaction Complete Interrupt"_ is fired. This tells the Slave that the incoming byte is ready for processing.
1. The Slave takes a certain amount of time to process the incoming 'Call Byte 1'.
1. The Slave loads the 'Response Byte 1' into the SPDR.
1. The Slave counts 8 pulses of the CLK. This exchanges 8 bits of data.
1. After the pulsing, the Slave SPDR contains 'Master Call Byte 2'.
1. After the SPDR has been fully updated, the Slave _"SPI Transaction Complete Interrupt"_ is fired. This tells the Slave that the incoming byte is ready for processing.
1. The Slave takes a certain amount of time to process the incoming 'Call Byte 2'.
1. The Slave loads the 'Response Byte 2' into the SPDR.
1. The Slave counts 8 pulses of the CLK. This exchanges 8 bits of data.
1. After the pulsing, the Slave SPDR contains 'Master Cancel Byte'.
1. After the SPDR has been fully updated, the Slave _"SPI Transaction Complete Interrupt"_ is fired. This tells the Slave that the incoming byte is ready for processing.
1. The Slave sees the SS line go HIGH and stops listening for CLK pulses.
