# Problem statement:
Sometimes the slave does not catch the byte sent by the master. The master doesn't know that and simply reads back what he sent.  This value must be ignored. But how to know that an arbitrary byte is wrong?

# Solution
By coding the messages on 2 bytes, with master only writing to 4 most significant bits and the slave writing to 4 least significant bits, both parties can see who wrote the value that they are seeing in SPDR!

# Data Structures
The byte is divided into 2 parts:  ```[master | slave ]```
Or more formally, we encode  1 byte of master and 1 byte of slave on 2 bytes:
```
m0 m1 m2 m3 m4 m5 m6 m7 , s0 s1 s2 s3 s4 s5 s6 s7
becomes:
m0 m1 m2 m3 | s0 s1 s2 s3
m4 m5 m6 m7 | s4 s5 s6 s7
```
Note: the master messages parts must not be equal to ZERO! they are  of the form [abcd | efgh ] where abcd > 0 and efgh > 0 !!!

Master messages are of the form: Type, seq0, seq1, seq2... seqN.
Where Type are 4 bits with leading bit 1, i.e. 2s complement negative numbers. If types are named a, b, c etc. then their values are:

Type | Value
---- | -----
A    | 1000
B    | 1001
C    | 1010
D    | 1011

etc.

Suppose that type A had a response that was 1 byte long. This would make the outgoing messages:
* 1000  : the type
* 0001  : sequence 1 calling for first 1/2 byte
* 0010  : sequence 2 calling for second 1/2 byte
And the normal SPI messaging would be:

Master Send | Expected response
-----| ----
1000 | ignored 
0001 | first 1/2 byte of response
0002 | second 1/3 byte of response

This technique means that every message exchange begins with a lost reply. That would seem to be a small price to pay if it works!

# Algorithms
## Master
The master always initiates the transfer. 

If after after a transfer, the master sees a master outgoing message in the SPDR, he knows that the slave has not seen it so he should resend!

master wants to send a byte a|b and c is just filler 0b1111:
```
Send(a|b):
outVec = a,b,c
outIndex = 0
r0 <- transfer(outVec[outIndex++])
ignore r0
r1 <- transfer(outVec[outIndex])
while isMasterMsg(r1)  # i.e. r1 & (0b1111<<4): # something wrong
  r1 <- transfer(outVec[outIndex])
## here we have a good value in r1
  outIndex++
  r2 <- transfer(outVec[outIndex])
while isMasterMsg(r2)  # i.e. r1 & (0b1111<<4): # something wrong
  r2 <- transfer(outVec[outIndex])
## here we have a good value in r2
response <- r1<<4 | r2
return response
```
## Slave
The slave is always waiting for the master to start a transfer. 

The slave can only respond to what it sees in the SPDR after an SPI transfer complete event.

The slave knows that if the content of SPDR is an outgoing message, then the Master has not seen it yet, so it should not be touched. Otherwise, the SPDR should be updated w.r.t. the content of SPDR.

```
Slave loop:
  while(!SPItransferComplete)
    pass # do nothing
  if(!isSlaveMsg(SPDR))
    SPDR <- response(SPDR)
