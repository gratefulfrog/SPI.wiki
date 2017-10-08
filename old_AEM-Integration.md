# Getting it to Work with an AEM Board
## Issues
The AEM board works at _3.3v logic_ whereas the Arduino UNO _works at 5V_. These seem to be incompatible.

In our experiments, we have to use the Iteaduino MEGA as the master, but set to 3.3v mode. This means that the code has to be uploaded with the board set to 5v mode, then unplugged, then set to 3.3v mode and reconnected to the PC.

The `masterAndSlave.ino` file has bee changed to allow for manual setting of `#define SLAVE (0)` to allow to compile either the `Master` or `Slave` target.

The value of `#define BOARD_BOARD_ID`   needs to be set to `(BOARD_BOARD_1_ID)` in config.h file.

Once these things are taken care of, it works perfectly.

## Usage
After compiling and uploading:
* Upload the SLAVE app to the AEM board
* Upload the MASTER app to the Iteaduino board

Then open Serial Monitors to both devices.

Then:
1. Hold the reset buttons of both boards down,
1. Release the reset button on the AEM board, the wait for init message displays on the serial monitor,
1. Release the reset button of the Iteaduino and the serial display should began.

That's all there is to it!
