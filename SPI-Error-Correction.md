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
* 0011  : sequence 3 calling for second 1/2 byte
And the normal SPI messaging would be:

Master Send | Expected response
-----| ----
1000 | ignored 
0001 | first 1/2 byte of response
0003 | second 1/2 byte of response

This technique means that every message exchange begins with a lost reply. That would seem to be a small price to pay if it works!

# Algorithms
## Payload is one byte
### Master
The master always initiates the transfer. 

If after a transfer, the master sees a master outgoing message in the SPDR, he knows that the slave has not seen it so he should resend!

master wants to recover a single byte, he must send a, b and c is just filler 0b0011:
```
a : type byte, is negative, i.e. 0b 1000 0000, this calls for 1st half of the byte
b : is call for 2nd 1/2     i.e. 0b 0001 0000  this calls for 2nd half of the byte
c : is filler               i.e. 0b 0011 0000  this allows the collection of the 2nd half of the byte
Send(a,b,c):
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
### Slave
The slave is always waiting for the master to start a transfer. 

The slave can only respond to what it sees in the SPDR after an SPI transfer complete event.

The slave knows that if the content of SPDR is an outgoing message, then the Master has not seen it yet, so it should not be touched. Otherwise, the SPDR should be updated w.r.t. the content of SPDR.

```
Slave loop:
  while(!SPItransferComplete)
    pass # do nothing
  if(isMasterMsg(SPDR))
    SPDR <- response(SPDR)
```
## Payload is N Bytes:
### Master 
master wants to recover N bytes, he must send (a, b), (b c) x N-1 and d is just filler 0b0011 0000:

```
a : type byte, is negative, i.e. 0b 1000 0000, this calls for 1st half of the 1st byte
b : is call for 2nd 1/2     i.e. 0b 0001 0000  this calls for 2nd half of the 1st byte
c : is call for 1st 1/2     i.e. 0b 0010 0000  this calls for 1st half of the 2nd byte 
b : is call for 2nd 1/2     i.e. 0b 0001 0000  this calls for 2nd half of the 2nd byte
...
c : is call for 1st 1/2     i.e. 0b 0010 0000  this calls for 1st half of the Nth byte 
b : is call for 2nd 1/2     i.e. 0b 0001 0000  this calls for 2nd half of the Nth byte

d  : is filler              i.e. 0b 0011 0000  this allows the collection of the 2nd half of the Nth byte

Send(outVec = a,b,c,b,c,...d):
responseLis = []
r0 <- transfer(outVec[0])  # ignore response, but call for 1st 1/2 byte
for outByte in outVec[1:]: now we iterate ...
  responseLis += transfer(outByte)
  while(isMasterMsg(responseLis[-1]): 
    # we got bad data...
    responseLis = responseLis[:-1]
    responseLis += transfer(outByte) 
# at this point the response list contains 1/2 bytes ready for re-assembly
return [[responseLis[i]<<4 | responseLis[i+1]] for i in range(0, len(responseLis), 2)]
# we return the list of N bytes recovered from the slave

To get a uint32_t from them, we would call (in python3):
int.from_bytes(byteVec,byteorder='little', signed=False)

To get a float from them, we would call (in python3):
struct.unpack('f',struct.pack('4B', *byteVec))[0]

```
### Slave
The slave must respond to 4 kinds of Bytes:
* Type                        : is a byte of the form 0b1xxx 0000
* call 2nd 1/2 byte           : is a byte of the form 0b0001 0000
* call 1st 1/2 byte           : is a byte of the form 0b0010 0000
* filler to get last 1/2 byte : is a byte of the form 0b0011 0000

Suppose Slave has a multi-byte value in outgoing that needs to be sent:
```
Slave loop:
  while(!SPItransferComplete)
    pass # do nothing
  if(isMasterMsg(SPDR))
    SPDR <- response(SPDR)

byte response(byte incoming){
  byte res = 0;
  static int i =0;  // note that this is a static and remembered between calls!
 
  // if we get a new Type, i.e. 1000 0000, then we start a new send of outgoing
  if (incoming & 0b10000000){
    bytePtr = (uint8_t*) & outgoing;
    res = (*(bytePtr+i))>>4 & 0b1111; // send 1st 1/2 byte of outgoing
  }
  else if (incoming == 0b10000){ // send second 1/2 byte of outgoing
    res = (*(bytePtr+i++) & 0b1111);
  }
  else if (incoming == 0b100000){ // send 1st 1/2 byte of outgoing
    res = (*(bytePtr+i))>>4 & 0b1111; // send 1st 1/2 byte of outgoing
  }
  else { // we got filler 
    incOutgoing();  // this is general call to set outgoing to next outgoing value
    i=0;
  }
  return res;
}
```