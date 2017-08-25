# How should this work?

I am thinking that the master and slave agree on how they will collaborate. 

The master will loop:

    MasterLoop(){
      letSlaveWork(slaveWorkTime);
      gatherData();
    }

And the slave will have a loop and an ISR.  With proper timing, there is no need to worry about interrupt collisions and critical sections!

    volatile bool okToWork = true;  // initialized to **true** since slave needs to 
                                    // work before having data to send
    
    SlaveLoop(){
      if(okToWork){
        doWork();
      }
    }
    ISR(SPI_STC_vect){
      static qDim_t outIndex = 0;
      if(SPDR == 'a' || outIndex == 0){
        popAndPut(outVec);  // this takes the next outgoing data struct and puts it in the outVec of bytes
      }
      SPDR = outVec[outIndex];
      okToWork = (outIndex == objectSizeMinusOne &&
	          isNullVec(outVec)) ;
      inc(outIndex,objectSize);  // inc outIndex mod objectSize
    }