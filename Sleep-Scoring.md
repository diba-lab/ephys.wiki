Details of the algorithm with figures: 
## `bz_EMGFromLFP.m`
calculates the correlation EMG by using the top and deepest channels of all the shanks.
## `PickSWTHChannel.m`
selects the channels that represent theta and delta band activity. Below are the details...
### To get only 'low-EMG' Slow-Waves, you can add below line into `ClusterStates_DetermineStates`.

```%% Re-Do this code (should be same as in ClusterStates_GetParams.m) to see if theta is bimodal```
```%This switch turns on a "schmidt trigger", or sticky trigger,```
```%which means that threshold crossings have to reach the```
```%midpoint between the dip and the opposite peak, this```
```%reduces noise. Passed through via histsandthreshs from checkboxes in```
```%TheStateEditor or 'stickytrigger',true in SleepScoreMaster via GetMetrics```
```if ~exist('stickySW','var'); stickySW = false; end```
```if ~exist('stickyTH','var'); stickyTH = false; end```
```if ~exist('stickyEMG','var'); stickyEMG = false; end```
```[~,~,~,~,NREMtimes] = bz_BimodalThresh(broadbandSlowWave(:),'startbins',15,...```
    ```'setthresh',swthresh,'diptest',false,'Schmidt',stickySW,'0Inf',true);```
```[~,~,~,~,hightheta] = bz_BimodalThresh(thratio(:),'startbins',15,...```
    ```'setthresh',THthresh,'diptest',false,'Schmidt',stickyTH,'0Inf',true);```
```[~,~,~,~,highEMG] = bz_BimodalThresh(EMG(:),'startbins',15,...```
    ```'setthresh',EMGthresh,'diptest',false,'Schmidt',stickyEMG,'0Inf',true);```
``_`NREMtimes=NREMtimes & ~highEMG;`_``
```REMtimes = (~NREMtimes & ~highEMG & hightheta);```
```%ACTIVE/QUIET WAKE:```
```WAKEtimes = ~NREMtimes & ~REMtimes;```
```QWAKEtimes =  WAKEtimes & ~hightheta; %Used later if QWake scored```



  
Do we want to use an outside clustering algorithm to determine states in lieu of the threholding implemented in buzcode/detectors/SleepScoreMaster?

How to deal with long/high channel count recordings:  
details here...