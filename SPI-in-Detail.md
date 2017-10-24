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

## From the Slave's point of view
1. The Slave sees the SS line go LOW and begins listening for clock pulses. _Note: The Slave does not know what to expect so cannot set the SPDR to anything meaningful._
1. The Slave counts 8 pulses of the CLK. This exchanges 8 bits of data.
1. After the pulsing, the Slave SPDR contains the content of the Master SPDR prior to pulsing. In this example, the Slave SPDR now contains a Query byte from the Master which will need to be processed.
1. After the SPDR has been fully updated, the Slave _"SPI Transaction Complete Interrupt"_ is fired. This tells the Slave that the incoming byte is ready for processing.
1. The Slave takes a certain amount of time to process the incoming byte. **This time must not be too long** because the Master will soon be pulsing the CLK and the response byte must be ready and loaded into the Slave SPDR before the pulsing begins. **It is critical that the Slave loads the SPDR before the pulsing begins** (see [section below](#slave-spi-transfer-complete-interrupt-processing-strategies))
1. The Slave loads the response byte into the SPDR.
1. The Slave counts 8 pulses of the CLK. This exchanges 8 bits of data.
1. After the pulsing, the Slave SPDR contains a byte that can be ignored since _the transaction is known to concern only a single byte,_
1. After the SPDR has been fully updated, the Slave _"SPI Transaction Complete Interrupt"_ is fired. This tells the Slave that the incoming byte is ready for processing. In the case of our single byte transaction, the Slave is now free to do something else.
1. The Slave sees the SS line go HIGH and stops listening for CLK pulses.

### Slave SPI Transfer Complete Interrupt Processing Strategies
The Slave processing subsequent to reception of the _SPI Transfer Complete Interrupt_ is quite subtle. There are several reasons for this:
* During the execution of the _SPI Transfer Complete Interrupt_ ISR (Interrupt Service Routine), i.e. the function that is called in response to the interrupt being fired, any new _SPI Transfer Complete Interrupt_ will be missed. This is because when an interrupt is fired, a flag is set and when the ISR exits, the flag is unset. Since there is only one flag, once it is set, any more setting of it will have no effect. However, any other interrupts which arrive will set their proper flags so they will be processed, i.e. their ISR will be called, once the _SPI Transfer Complete Interrupt_ ISR exits. 
* The Slave cannot know when the Master will begin pulsing the CLK to perform the next transfer. This means that the amount of time that the Slave requires to process the incoming byte and load the response into the SPDR must be deterministic and less than the time that the Master allows for the Slave processing. **This is absolutely critical.**

There are basically two strategies for handling the  _SPI Transfer Complete Interrupt_. 
* The _SPI Transfer Complete Interrupt_ ISR simply sets a volatile flag and the Slave sees that flag in the its main loop, then reads the content of the SPDR and loads the response byte back into the SPDR,
* The _SPI Transfer Complete Interrupt_ ISR fully processes the content of the SPDR and loads the response back into the SPDR.

#### The ISR simply sets a flag
Although at first look this may seem like the way to go, it has a hugely penalizing downside. This is because of the way the ISR is processed. In the absence of interrupts, the Slave simply executes, step by step, the function calls in its main loop. To be able to process a flag set in an interrupt, somewhere in the loop there must be a sequence like this:
```python
if flag:
  do_flag_stuff()
  unset_flag()
else:
  do_normal_stuff()
```
The potential problem is that the interrupt can fire at any time and it may happen that it fires just an instant after the evaluation of the `if flag:`. In that case, the ISR will set the flag and return. The main loop will continue and fully execute all the work in `do_normal_stuff()`. The time it takes to execute that work is generally non-deterministic. But, we know from above that the processing of an incoming byte must be performed in a deterministic amount of time because the response must be loaded into the SPDR before the Master again begins to pulse the CLK! 

That is the reason why this strategy will lead to erroneous communication. For example, suppose that the Slave has not had time to load the SPDR with its response when CLK pulsing commences. In that case, the SPDR will still contain the incoming byte, i.e. the byte that the Master just sent, and this byte will be transferred back to the Master. The Master will then receive the same byte it sent, but will assume that it was the Slave's response! In the event that the Master could interpret the byte it received, the Master would think that the Slave missed the  _SPI Transfer Complete Interrupt_. However, in general the Master cannot interpret a data byte sent by the Slave and would simply assume that the byte was valid data and process it accordingly! This would certainly lead to errors! (Note: encoding of the bytes exchanged would potentially allow the Master to realize that the response was invalid and act accordingly. This encoding is [discussed below.](#error-detection-and-beyte-encoding))

qsdf
qsdf
qsd
fqs
df

qsdf

qsd

sqdf

qsdf

qs

sfdf

sdf

sf

f

### Error Detection and Byte Encoding
An astute reader may think that good coding could allow the Master to realize that 



![SPI Query Response 3 Bytes](https://github.com/gratefulfrog/SPI/blob/master/RPI/Python/App/Dox/UML/SPI_Query_Response_3_Bytes.svg)


Some more text at the end?