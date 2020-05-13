You can use rclone to copy entire folders over via the command line, either from your desktop the google drive, or between your personal google drive and the lab team drive. To do so, you need to first [set-up rclone](https://github.com/diba-lab/ephys/wiki/rclone-setup/). Once that is done, you can copy things over from your personal google drive to the team drive as follows:

1) Do a dry run using rclone copy to ensure you have entered everything correctly and correct any misspellings you might see:  
``>> rclone copy --drive-server-side-across-configs --dry-run (your_drive_name):/path_to_folder (team_drive_name):/path_to_teamdrive_folder -P``  
e.g., I would type the following to transfer my recording from Rat615 on 2/14/2020:  
  ``>> rclone copy --drive-server-side-across-configs --dry-run umich_mydrive:/Rat615/Rat615_2020-02-14_09-57-16/ diba_teamdrive:/Nat/Rat615/Rat615_2020-02-14_09-57-16/  -P``  

2) Do the real copy. Use the same format as step 1 but with the ``--dry-run`` removed, e.g.:  
``>> rclone copy --drive-server-side-across-configs umich_mydrive:/Rat615/Rat615_2020-02-14_09-57-16/ diba_teamdrive:/Nat/Rat615/Rat615_2020-02-14_09-57-16/  -P``  
  
* Note that the ``-drive-server-side-across-configs`` flag is vital! Without it you will be downloading and then re-uploading instead of using google's servers to transfer everything. The ``-P`` flag is also important to display real-time progress on your transfer.</ul>
  
3) Do an integrity check to make sure all your files copied over correctly.


<ul> You can use linux style commands to copy a folder from your personal drive to the team drive in the following manner: ``>> rclone copy --drive-server-side-across-configs (your_drive_name_here):/path_to_folder (team_drive_name_here):/path_to_teamdrive_folder -P``  
  e.g., I would type the following to transfer my recording from Rat615 on 2/14/2020:  
  ``>> rclone copy --drive-server-side-across-configs umich_mydrive:/Rat615/Rat615_2020-02-14_09-57-16/ diba_teamdrive:/Nat/Rat615/Rat615_2020-02-14_09-57-16/  -P``  
* Note that the ``-drive-server-side-across-configs`` flag is vital! Without it you will be downloading and then re-uploading instead of using google's servers to transfer everything. The ``-P`` flag is also important to display real-time progress on your transfer.</ul>
  
Once you are done, you need to do a final check for file integrity to make sure nothing got corrupted along the way:
  ``>>rclone check (your_drive_name_here):/path_to_folder (team_drive_name_here):/path_to_teamdrive_folder``  
If you see no errors, you are good to do. If you do see an error, you can figure out exactly which files don't match by running the same command with the ``-vv`` flag and looking for and ``ERROR`` messages:
  ``>>rclone check (your_drive_name_here):/path_to_folder (team_drive_name_here):/path_to_teamdrive_folder -vv``  
* Note that rclone should do this along the way and alert you if a file doesn't transfer properly, but better safe than sorry!  

You can also use a similar method to transfer from your local computer, e.g.:  
  ``>> rclone copy /data/Rat615/Rat615_2020-02-14_09-57-16/ diba_teamdrive:/Nat/Rat615/Rat615_2020-02-14_09-57-16/  -P``
  
**BIG KNOWN ISSUE**: Google drive has an unwritten 750GB/day per user limit on server side data transfers, which means you likely can't transfer all your recordings to the shared drive in one fell swoop. So, make sure you upload to your personal drive and then rclone copy to the team drive IMMEDIATELY after a recording is finished!