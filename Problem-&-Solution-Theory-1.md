# Interrupts are the issue (?)

The Slave ISP does heap deallocation (pop), and way too much stuff. Somehow this is screwing up the slave

# Symptoms
* bad outgoing TVS detected by slave , followed by slave crash, would indicate pointers lost or memory overflow?

# Solution path
1. make the q a static vector of tvs structs, allocated once and never deleted. pushing and popping are physical copies.
2. make the Slave Loop a state machine:
* state 0: waiting to init
* state 1: waiting to give board id
* final state : waiting to give next tvs

to each state corresponds:
*  an outPtr address where the bytes are waiting
*  a nb of bytes to send 

3. fix the Slave SPI ISR:
    1. if command, set state, sendI<-0
    1. if sendI < lim, SPDR <- *(outPtr + sendI++)
  