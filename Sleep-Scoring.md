Details of the algorithm with figures: 
1. `bz_EMGFromLFP.m` calculates the correlation emg by using top and deepest channels of all the shanks.
2. `PickSWTHChannel.m` selects the channels that represents theta and delta band activity. Below are the details....
  
  
Do we want to use an outside clustering algorithm to determine states in lieu of the threholding implemented in buzcode/detectors/SleepScoreMaster?

How to deal with long/high channel count recordings:  
details here...