Details of the algorithm with figures:

* `bz_EMGFromLFP.m` calculates the correlation EMG by using the top channels of all the shanks.
To get the function run on specific channels, use `'restrictChannels',EMGChannels` in `SleepScoreMaster`.
```matlab
EMGFromLFP = bz_EMGFromLFP(basePath,'overwrite',overwrite,...
                                     'rejectChannels',rejectChannels,'noPrompts',noPrompts,...
                                     'saveMat',savebool,'restrictChannels',EMGChannels);

```
***

* `PickSWTHChannel.m` selects the channels that represent theta and delta band activity. Below are the details...

***

* To get only 'low-EMG' Slow-Waves, you can add the below line into `ClusterStates_DetermineStates`.

```matlab
%% Re-Do this code (should be same as in ClusterStates_GetParams.m) to see if theta is bimodal
%This switch turns on a "schmidt trigger", or sticky trigger,
%which means that threshold crossings have to reach the
%midpoint between the dip and the opposite peak, this
%reduces noise. Passed through via histsandthreshs from checkboxes in
%TheStateEditor or 'stickytrigger',true in SleepScoreMaster via GetMetrics
if ~exist('stickySW','var'); stickySW = false; end
if ~exist('stickyTH','var'); stickyTH = false; end
if ~exist('stickyEMG','var'); stickyEMG = false; end
[~,~,~,~,NREMtimes] = bz_BimodalThresh(broadbandSlowWave(:),'startbins',15,...
    'setthresh',swthresh,'diptest',false,'Schmidt',stickySW,'0Inf',true);
[~,~,~,~,hightheta] = bz_BimodalThresh(thratio(:),'startbins',15,...
    'setthresh',THthresh,'diptest',false,'Schmidt',stickyTH,'0Inf',true);
[~,~,~,~,highEMG] = bz_BimodalThresh(EMG(:),'startbins',15,...
    'setthresh',EMGthresh,'diptest',false,'Schmidt',stickyEMG,'0Inf',true);
%** added **
NREMtimes=NREMtimes & ~highEMG;
%**
REMtimes = (~NREMtimes & ~highEMG & hightheta);
%ACTIVE/QUIET WAKE:
WAKEtimes = ~NREMtimes & ~REMtimes;
QWAKEtimes =  WAKEtimes & ~hightheta; %Used later if QWake scored

...

```
You can always change the entire function when you edit scores in `State Editor`. If you open the menu to change the thresholds (Hit `A`) and hit `recalculate` editor re-runs this function again.
***
For detecting Q-Wake states
* Add also the below line into `ClusterStates_DetermineStates`.
```matlab
...
if ~exist('scoreQW','var'); scoreQW = false; end
%** added **
scoreQW=true;
%**
if scoreQW
    IDX.states(QWAKEtimes) = 2;
    IDX.statenames{2} = 'QWAKE';
end
...
...
%% Fill in gaps with 0, by converting to intervals and then back to indices/timestamps
INT = bz_IDXtoINT(IDX);
IDX = bz_INTtoIDX(INT,'statenames',{'WAKE','QWAKE','NREM','','REM'});
%% Minimum Interuptions
...
```
***

Do we want to use an outside clustering algorithm to determine states in lieu of the thresholding implemented in buzcode/detectors/SleepScoreMaster?

How to deal with long/high channel count recordings:  
details here...