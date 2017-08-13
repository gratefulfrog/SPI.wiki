# Overview

This repo contains Arduino code that implements various forms of SPI.

We use a Iteaduino MEGA 2650 (we could not use a normal Arduino MEGA because it does not break out the USART pins) to collect data from some ADCs (AD7698) via USART (SPI) with the 2650 acting as master. The data is time-stamped and stored in a FIFO queue. 

We use an Arduino UNO to collect the data from the Iteaduino via HW SPI with the UNO acting as master and the Iteaduino as slave.

## Timing
If the MEGA is allowed to run full speed, the UNO cannot poll it often enough to prevent the MEGA's queue from overflowing. We use a loop & skip strategy to allow the UNO time to collect the data. This means that at each pass of  the MEGA loop, a single ADC will be polled and its data enqueued. When there are no more ADC's to poll, the MEGA will run its loop without doing anything for a certain number of iterations (SLAVE_LOOP_ITERATIONS). Then it will again poll the ADCs. The value of SLAVE_LOOP_ITERATIONS can be tuned to the smallest value that does not blow out the queue. 

## Interrupts
We use the SPI interrupts to trigger the MEGA (slave) in reaction to a command from the UNO (master). The use of interrupts is delicate:
* all actions on the queue must be wrapped in protective `noInterrupts()`/`interrupts()` calls.
* the SPI interrupt handler and all functions called from it cannot allocate memory. Serial.print cannot be safely used from the handler.

These constraints make the code a bit more complex, but we are not yet doing rocket science!
## Shared Code
Since many of the data structures need to be shared between the UNO and the MEGA, a single project directory is used: Integrated_SPI/masterAndSlave. The main file `masterAndSlave.ino`  uses the test `(SIGNATURE_1 == 0x98 && SIGNATURE_2 == 0x01)` to determine if the compilation target is a MEGA, and thus a slave or not and thus a Master.

The abstract App class had 2 concrete children which are instantiated as a result of the test.
* **MasterApp**: runs the master application for a UNO,
* **SlaveApp**: runs the slave for the MEGA.
