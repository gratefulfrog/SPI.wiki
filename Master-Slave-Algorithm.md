# How should this work?

I am thinking that the master and slave agree on how they will collaborate. 
* The master lets the slave work for a certain NB_SLAVE_ITERATIONS,
  then the MASTER polls the slave for all its data.
* the slave works for NB_SLAVE_ITERATIONS of loops, then waits to be polled for all its data.

Problem: how does the Master know how to wait for NB_SLAVE_ITERATIONS ?

The master will loop:

    MasterLoop(){
      letSlaveWork(slaveWorkTime);
      gatherData();
    }

And the slave will have a loop and an ISR.  With proper timing, there is no need to worry about interrupt collisions and critical sections!

    volatile bool okToWork = true;  // initialized to **true** since slave needs to 
                                    // work before having data to send

    bool updateWorkCounter(bool okW){
      static bool lastResult = false;
      static uint16_t seqCounter = 0;
      if (!okW){
        return false;
      }
      // if we get here, okW must be true!
      seqCounter = (!lastResult) ? NB_SLAVE_ITERATIONS //  start a new sequence
                                 : seqCounter -1;
      return lastResult = seqCounter > 0;
    }

    SlaveLoop(){
      okToWork = updateWorkCounter(okToWork);
      if(okToWork){
        work();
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