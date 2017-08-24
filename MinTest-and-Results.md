# What a struggle

After a huge effort, we can finally run a master/slave pair with no errors. This works both for an Uno and an RPI master and an iteaduino Mega slave.

[The Code!](https://github.com/gratefulfrog/SPI_Slave_experiments/tree/master/miniTest)

What was wrong? Nearly everything!
* interrupts disrupting the non ISR processing,
* the master going too fast for the slave to keep up.
* incomprehension as to what happens when the slave receives an poll...

# What have we demonstrated?

The slave keeps a uint32_t counter and at each poll:
* sends the current value (4 bytes),
* increments the value

The master polls and receives 4 bytes. These are converted to a uint32_t and compared to the previous value received. If the new value is one greater than the previous, all is ok and we continue. If not, we display the error and stop.

# What are the key elements?
* the master must wait after each byte sent/received to allow the slave time to get the next byte ready. This times is the timeout currently set to 100 microseconds.
* the master must wait at each full loop, for loopPause of 1 millisecond to allow the slave time to prepare the next uint32_t.
* when running the slave with SLOW_CLOCK, the master polling frequency and timeouts between bytes must be adjusted as well!

With these considerations, we have made it work!

[the video](https://youtu.be/at1AEbj8SVQ) 

# AEM board slave
For some reason this is not working like the Iteaduino mega.

To get it to work, I set the slave to SLOW_CLOCK and the master to much slow polling, both delay between bytes and delay after full message.

It seems to work with the values:
* timeout = 1500; // us
* loopPause = 50; // ms