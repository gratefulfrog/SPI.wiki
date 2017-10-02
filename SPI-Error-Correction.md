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

# Algorithms
## Master
master wants to send a byte a|b and c is just filler 0b1111:
```
Send(a|b):
r0 <- transfer(a<<4)
ignore r0
r1 <- transfer((b<<4)
if r1 & (0b1111<<4): # something wrong
  reset <- true
else:
  r2 <- transfer(c<<4)
  if r2 & (0b1111<<4) # something wrong
    reset <- true
  else:
    response <- r1<<4 | r2
if reset:
  return (send (a|b))
else:
  return response
```
