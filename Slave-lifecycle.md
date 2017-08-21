Here we are following the life of various entities in the slave App from debugging version

# Instantiation (setup)
1. in slave.ino setup, app = new SlaveApp().
2. in slaveApp.cpp: 
    1. App is instantiated (app.cpp) Serial.begin
    1. SPI ISR is attached.
    1. theTimeStamper is instantiated
    1. the board is instantiated
    1. in board.cpp : q is instantiated
    1. ADCMgr instances created by  `new YADCMgr(boardUSARTChannels[i],q);`
    1. in ADCMgr.cpp, ADCMgr is instantiated with pointer to q, adc ID, nb of channels
    1. YADCMgr is instantiated, creating yspi instance, AD6798 instance, running self test

# loop
1. app->loop(), i.e. SlaveApp.loop()  (can be interrupted by SPI ISR)
    1. if not init, waiting for init 
    1. if init, board->loop(), adcMgrVec[counter]->runLoop();  only for counter < nb adcs, but counter goes on ...
    1. for each channel, `checkAndPush(channel);`
    1. a tvs is allocated from heap, its values assigned, if is valid, push its address onto q, if not delete it.
1. SlaveApp::SPI_ISR: this means that a byte is ready in SPDR to be read and in 20 us, the reply has to be ready! 
    1. if its a null char,
        1. if sendIndex < lim, put the value of outPtr in SPDR,
    1. if not a null char, command <- SPDR, and fillstruct is called
        1. fillstruct sets up the reply, which may involve:
        1. board->pop()
            1. if the ptr popped is not NULL, its value is copied to a static tvs, and the pointed TVS is deleted!!!