## <u>Data to archive/share</u>  
Here is a list of data we DEFINITELY want on the shared drive. Make sure you copy everything over in the proper file/directory structure ([OpenEhys](https://github.com/diba-lab/ephys/wiki/OpenEphys-Structure) or [Neuralynx](https://github.com/diba-lab/ephys/wiki/Neuralynx-Structure)!  If your data doesn't match this structure, be sure to note this in the spreadsheet.
  

**Raw Data**:  
* .dat files  
* .xml recording files from Open-Ephys or Neuralynx  
* .npy files for any events and timestamps
* CPU/recording time synchronization info: (e.g. sync_messages.txt and structure.oebin found in the "recording" folders for OpenEphys recordings).  
* Any video tracking files from OptiTrack (.tak, .csv, etc.). Wherever possible put in the same folder as the .dat file they correspond to OR if they span multiple recordings create a "Experiment Notes.txt" file to make it clear how to match up with neural data.


**Processed Data**:  
* .nrs files for neuroscope  
* .eeg files if data has been downsampled for sleep scoring or lfp analyses  

**Clustering Data**:  
* .clu, .fet, .npy, etc. files with cluster info in the appropriate named folder (spyking_circus, klustakwik2, kilosort2, etc.) depending on which spike-sorting program we settle on. Put in the same folder as the .dat file they correspond to.
  
**Sleep Scoring Data**  
  
**All Other Relevant Data That May be Missed Here**




The standard formats/directory structures we use are listed here:  
[OpenEphys](https://github.com/diba-lab/ephys/wiki/OpenEphys-Structure)  
[Neuralynx](https://github.com/diba-lab/ephys/wiki/Neuralynx-Structure)  
  
<b>Note that you don't necessarily need to use the same directory structure as listed above as long as you include all the required files in the above links.</b>

All behavioral tracking files (e.g. .tak, .avi, and .csv files from OptiTrack) should be included in the same directory as the .dat file (Neuralynx?) or its top-level parent directory (OpenEphys). In the event one behavioral tracking file spans multiple different ephys recordings, a separate link to the tracking file location should be listed in data-sharing spreadsheet.

Any clustering info (e.g. .prb files, .params files, and any output files from spike-sorting software) should be shared in the same directory as the .dat file.

