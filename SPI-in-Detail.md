# Single Byte Query/Response
This sequence diagram shows what happens when the Master queries the Slave for a singly byte response.

![SPI Query Response 1 Byte](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/App/Dox/UML/SPI_Query_Response_1_Byte.svg)

## From the Master's point of view
1. The Master sets the SS line LOW so that the Slave will begin listening for clock pulses,
1. The Master gives the Slave some time to react to the SS LOW, in the meanwhile. During this time, The Master loads the outgoing query byte into the SPDR (SPI Data Register),
1. The Master pulses the CLK line 8 times. This exchanges 8 bits of data,
1. After the pulsing, the Master SPDR contains the content of the Slave SPDR prior to pulsing, Since this was the 1st transaction, the Slave could not respond with anything meaningful. The Master simply ignores the value that is now in the SPDR,
1. The Master allows a certain amount of time to pass. **This time must be long enough** to allow the Slave to prepare the response byte and load it into the Slave SPDR. **It is critical that the Slave has enough time to load the Slave SPDR,**
1. The Master pulses the CLK 8 times.
1. At this point, the Master SPDR contains the Slave's response to the query byte previous transferred
 and can do something with it,
1. The Master allows a certain amount of time to pass so that the Slave can finish any processing. _Note: this is not really necessary at the end of the transfer sequence._
1. the Master sets SS HIGH to tell the Slave to stop listening for CLK pulses.



![SPI Query Response 3 Bytes](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/App/Dox/UML/SPI_Query_Response_3_Bytes.svg)


Some more text at the end?