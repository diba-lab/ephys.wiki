All recording sessions need to be backed up and logged in the lab [spreadsheet](https://docs.google.com/spreadsheets/d/1EV-KYkCYuO9a7rKfMy6BN3XBzPwUv14-apfISGo-d_0/edit#gid=1857253798) for easy access and sharing. How do we do this?  There are 3 basic steps.

## 1) Back it up immediately!

After a recording, immediately transfer your [data](https://github.com/diba-lab/ephys/wiki/Files-to-Archive) from the hard drive to cloud storage on your personal google drive and then copy it over to the "Diba Lab Data" team drive (accessible from your umich.edu google drive). You can do this by:  
* a) (Not recommended) drag-and-drop directly to BOTH google drives from your local (recording) computer, or   
* b) (Recommended) dragging and dropping to your personal drive and then [copying over to the team drive using rclone](https://github.com/diba-lab/ephys/wiki/rclone-usage) via the command line.  
  
Option b will probably minimize the number of errors we see while archiving. See the [rclone setup](https://github.com/diba-lab/ephys/wiki/rclone-setup/) and [usage](https://github.com/diba-lab/ephys/wiki/rclone-usage) pages. (DON'T WORRY ABOUT COPYING OVER TO THE TEAM DRIVE UNTIL WE FIGURE OUT HOW TO COPY DATA SAFELY AND EFFICIENTLY. If you have time, however, trying to copy over from your personal drive to the team drive using rclone and giving Nat feedback on what worked would be awesome!)

## 2) Log the session  
Log all pertinent info in the lab [spreadsheet](https://docs.google.com/spreadsheets/d/1EV-KYkCYuO9a7rKfMy6BN3XBzPwUv14-apfISGo-d_0/edit#gid=1857253798), including a link to the folder where [all the required data](https://github.com/diba-lab/ephys/wiki/Files-to-Archive) lives (preferably on the team drive). If you are linking directly to your personal drive, make sure to include everyone in the lab on the share list as <u>VIEW ONLY</u> and select the "OFF - only specific people can access" option under "link sharing" (default setting is to allow editing).  See example screenshots here:   
![](https://github.com/diba-lab/ephys/blob/master/helpers/archiving/rclone/Correct%20Share%20settings%20for%20drive.png)  
![](https://github.com/diba-lab/ephys/blob/master/helpers/archiving/rclone/Correct%20Share%20settings%20for%20drive%202.png)
  
## 3) Upload any post-processed data  
After post-processing such as clustering/sleep scoring, upload all the pertinent files to the shared folder. Check out [here](https://github.com/diba-lab/ephys/tree/master/helpers/archiving/rclone) for helpful files to use with rclone for transferring over clustering specific files.

## <u>Data to archive/share</u>  
[Here](https://github.com/diba-lab/ephys/wiki/Files-to-Archive) is a list of data we DEFINITELY want on the shared drive.
