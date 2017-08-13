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

# How It Works
There are 2 levels of communication to be managed in the code:
1. UNO (Master) communicating with MEGA (Slave)
1. MEGA (Master) communicating with some number of ADCs (Slaves)

## UNO to MEGA `class MasterApp`
SPI is a subtle thing. Transfer operations are initiated by the Master. A byte is sent to the slave, and a byte is read from the Slave. However, the byte read is the response to the previous byte sent, not to the current byte. This is how it works:
1. UNO sends byte-0
1. UNO sends byte-1 and receives reply to byte-0
1. UNO sends byte-2 and receives reply to byte-1
1. etc.

The UNO has 3 commands, or queries that it can send to the MEGA:
* **Initialization**: the MEGA sets initializes its data structures and replies with the value of the current time in microseconds. The UNO reads and processes it, then sends the next command.
* **Board ID**: The MEGA replies with its board id (GUID). The UNO reads and processes it, then sends the next command.
* **Acquire Data**: The MEGA replies with a data struct popped from its queue. The UNO reads and processes it, then sends another **Acquire Data** command, forever. It is important to realize that the UNO needs a response, so even if there is no data available, the MEGA must reply. If that happens, the MEGA will send a nullReturn which is a struct with a special id meaning it should be ignored. Likewise, the UNO must send bytes to the MEGA to allow it to send data structures that are bigger than one byte. A null Character is used to allow this.

However, these commands cannot be sent just at any time. At power up, the MEGA waits for an **Initialization** command. Once received, it is ready to do business and can field any command, other than another **Initialization**.

When the UNO received data, it is processed by an indirect call to a processing function. Currently, the only processing is to `Serial.print` the data to a monitor. In the future, if the data were to be genuinely processed, only the value of the pointer needs to be changed to a function that does appropriate processing, e.g. write to disk, send over wifi, etc.

## MEGA to UNO `class SlaveApp`
The slave side of the top level comms is more complex than the master.

Upon instantiation, the Slave (MEGA) sets itself up as an SPI slave on the HW SPI pins.  It then actives the SPI interrupts with the handler `SlaveApp::SPI_ISR()`  via indirection from the `app` pointer in the main file `masterAndSlave.ino`. The SlaveApp then instantiates `theTimeStamper` from the heap. This is a publicly available instance that can be used anywhere within the Slave.  Finally, the SlaveApp instantiates its `board` pointer which points to a fresh heap allocated instance of the Board Class, and obtains the boardID from the new board instance.

At this point the SlaveApp is ready to enter its loop.

The `loop()` has 2 states:
* waiting to be initialized: a message is constantly sent to the Serial monitor,
* initialized: upon init a message is displayed, then at each pass, the `board loop()` is called. The Q size is monitored at each iteration and if it is increasing a message is sent to Serial.

However, since we are using SPI interrupts, the loop can be paused if a byte arrives via HW SPI. This causes the `SPI_ISR()` to be called. Here, the byte is read and evaluated.
* if it is NOT the `nullChar`, then it is a command so the SlaveApp's member variable is updated and the appropriate outgoing data structures are filled by a call to `fillStruct()`. This may include popping an element of the Board's queue if available. 
* Finally, the next outgoing byte is loaded into the SPDR (SPI Data Register) so the UNO can get it.

## MEGA to ADCs 
### `class Board`
The Board class acts as a middle man between the `SlaveApp` and the ADCs (which are managed by `ADCMgr` class instances).

At instantiation, a queue is created from the heap and configuration data is used to create the board's ADC manager instances. The GUID is initialized.

At each iteration of the loop, an ADC manager is polled and its `runLoop` method is called. Once all the ADC managers have been polled, the loop continues to iterate, doing nothing, up to SLAVE_LOOP_ITERATIONS times. This is to allow the UNO to collect data accumulated in the queue without enqueuing more and blowing out the queue. 
### `class ADCMgr`
The Board instance has an instance of `ADCMgr` for each ADC that is attached to it.  In previous experiments, this class was called `YTestApp`. It has been adapted to work in the board envt.

At instantiation, the yspi is created on the appropriate USART channel from config data. An AD7698 instance is created and self tested. If any of these operations fail, a message is sent to Serial and the program goes into an infinite loop, blocking everything.

When the `ADCMgr::runLoop()` is called, each channel of the adc is polled. Its value is time-stamped and pushed onto the queue. The ADC ID and Channel ID are encoded and are also included in the data structure that is enqueued. 

# The End
That's all there is to it!