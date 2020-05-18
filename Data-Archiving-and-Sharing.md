All recording sessions need to be backed up and logged in the lab [spreadsheet](https://docs.google.com/spreadsheets/d/1EV-KYkCYuO9a7rKfMy6BN3XBzPwUv14-apfISGo-d_0/edit#gid=1857253798) for easy access and sharing. How do we do this?  There are 3 basic steps.

## 1) Back it up immediately!

After a recording, immediately transfer your data from the hard drive to cloud storage on your personal google drive and then copy it over to the "Diba Lab Data" team drive (accessible from your umich.edu google drive). You can do this by:  
* a) (Not recommended) drag-and-drop directly to BOTH google drives from your local (recording) computer, or   
* b) (Recommended) dragging and dropping to your personal drive and then copying over to the team drive using rclone via the command line.  
  
Option b will probably minimize the number of errors we see while archiving. See the [rclone setup](https://github.com/diba-lab/ephys/wiki/rclone-setup/) and [usage](https://github.com/diba-lab/ephys/wiki/rclone-usage) pages. (DON'T WORRY ABOUT COPYING OVER TO THE TEAM DRIVE UNTIL WE FIGURE OUT HOW TO COPY DATA SAFELY AND EFFICIENTLY)

## 2) Log the session  
Log all pertinent info in the lab [spreadsheet](https://docs.google.com/spreadsheets/d/1EV-KYkCYuO9a7rKfMy6BN3XBzPwUv14-apfISGo-d_0/edit#gid=1857253798), including a link to the folder where the data lives (preferably on the team drive). If you are linking directly to your personal drive, make sure to include everyone in the lab on the share list as <u>VIEW ONLY</u> and select the "OFF - only specific people can access" option under "link sharing" (default setting is to allow editing).  See example screenshots here:   
![](https://github.com/diba-lab/ephys/blob/master/helpers/archiving/rclone/Correct%20Share%20settings%20for%20drive.png)  
![](https://github.com/diba-lab/ephys/blob/master/helpers/archiving/rclone/Correct%20Share%20settings%20for%20drive%202.png)
  
## 3) Upload any post-processed data  
After post-processing such as clustering/sleep scoring, upload all the pertinent files to the shared folder. Check out [here](https://github.com/diba-lab/ephys/tree/master/helpers/archiving/rclone) for helpful files to use with rclone for transferring over clustering specific files.

## <u>Data to archive/share</u>  
Here is a list of data we DEFINITELY want on the shared drive. Make sure you copy everything over in the proper file/directory [structure](https://github.com/diba-lab/ephys/wiki/File-Structures)!  If your data doesn't match this structure, be sure to note this in the spreadsheet.
  

**Raw Data**:  
* .dat files  
* .xml recording files from open-ephys of Neuralynx  
* .npy files for any events and timestamps
* CPU/recording time synchronization info: (e.g. sync_messages.txt and structure.oebin found in the "recording" folders for OpenEphys recordings).  
* Any video tracking files from OptiTrack (.tak, .csv, etc.).


**Processed Data**:  
* .nrs files for neuroscope  
* .eeg files if data has been downsampled for sleep scoring or lfp analyses  

**Clustering Data**:  
* .clu, .fet, .npy, etc. files with cluster info in the appropriate named folder (spyking_circus, klustakwik2, kilosort2, etc.) depending on which spike-sorting program we settle on. Put in the same folder as the .dat file they correspond to.
  
**Sleep Scoring Data**  
  
**All Other Relevant Data That May be Missed Here**
