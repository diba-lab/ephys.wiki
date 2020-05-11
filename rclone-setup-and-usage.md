We use rclone to enable command-line transfers from your personal google drive to the Diba Lab team drive. Below are instructions synthesized from https://rclone.org/drive/ for setting up rclone for both drives. (Note that there are a couple key differences from what is online below, but be sure to check there in case of updates).

1) type in the following in a bash terminal:
``>> curl https://rclone.org/install.sh | sudo bash``

2) (Optional but recommended by the rclone documentation to speed up your transfers) Get your own google client ID through the google services API. I've reproduced all the direction from(https://rclone.org/drive/#making-your-own-client-id here:  
  a) Go to: https://console.developers.google.com/ for your umich account.  
  b) Create a new project if you haven't already (click on plus sign in the middle of the screen to do so). I named mine "my umich drive rclone"  
  c) Under “ENABLE APIS AND SERVICES” search for “Drive”, and enable the “Google Drive API”.  
  d) Click “Credentials” in the left-side panel (not “Create credentials”, which opens the wizard). If you haven't already set the OAuth consent screen product name, click the bottom toward the top right to do so, and fill in rclone for the product name. Then click “Create credentials” (+ sign next to "Credentials" toward the top of the screen), then “OAuth client ID” (Note that you will NOT see "OAuth client ID" if you don't set up the consent screen first).  
  e) Choose "Internal" for user type.
  f) Choose an application type of “other”, and click “Create”. (the default name is fine)  
  g) It will show you a client ID and client secret. Use these values in rclone config to add a new remote or edit an existing remote.  

3) Type in the following command in bash and follow the directions (note that you will do this two times, once for your personal google drive and a second time for the shared/team drive):  
  ``>> rclone config``  
  a) type "n" to install new remote when you see the prompt: "No remotes found - make a new one"  
  b) type in a name for your drive.  Make this something clear and easy to type I used "mydrive_umich" for my drive and "diba_teamdrive" for the team drive the second time around.  
  c) You will see a list of tons of cloud storage services. type in the number for google drive "drive".  
  d) enter in the client ID and client secret you got in step 2f when prompted, or hit enter to use the defaults if you didn't.  
  e) when you see ``scope>`` enter in 1 to give full access.  
  f) ``root_folder_id>`` Hit Enter
  g) ``service_account_file>`` Hit Enter
  h) type "n" when asked to ``Edit advanced config?``
  i) type "y" when asked to ``Use auto config?`` and follow the prompts in the browser tab that opens to grant access.
  j) type "n" for your own drive and "y" for the team drive if this is your second time through
  k) you should see something like this pop up: 
    ``--------------------
    [mdrive_umich]
    type = drive
    client_id = blah.apps.googleusercontent.com
    client_secret = blahblah
    scope = drive
    token = {"access_token":"blahblahblah","token_type":"Bearer","refresh_token":"blehblahbleh","expiry":"2020-04-29T12:36:20.296299773-04:00"}``  
  l) type "y" for "yes this ok"  
  m) you should see text pop up for ``Current remotes:`` and see a drive with the name ``(your_drive_name)`` and type ``drive``. Hit "n" to configure a new remote and go back to 2b. Type "y" when you get to step j to select it as a team drive.  
  n) IMPORTANT: after you hit "y" to configure as a team drive, you should be prompted to select ``Diba Lab Data`` from a list of team drives you are a member of. Enter the appropriate number!  
  o) hit "q" to exit config.  
    
4) Check everything is working by listing the directories in the top level of each drive. 
  ``>> rclone lsd (your_drive_name_here): (e.g. for me >> rclone lsd mdrive_umich:)``  
  ``>> rclone lsd (team_drive_name_here)``  
  You should see a list of all the DIRECTORIES in the root folder of each drive. 
    
5) Ok, now you've set up everything properly, copy the folder you want over!  
  
4) You can use linux style commands to copy a folder from your personal drive to the team drive in the following manner (not that the -P is important to display real-time progress on your transfer):
  ``>> rclone copy --drive-server-side-across-configs (your_drive_name_here):/path_to_folder (team_drive_name_here):/path_to_teamdrive_folder -P``  
  e.g., I would type the following to transfer my recording from Rat615 on 2/14/2020:  
  ``>> rclone copy --drive-server-side-across-configs umich_mydrive:/Rat615/Rat615_2020-02-14_09-57-16/ diba_teamdrive:/Nat/Rat615/Rat615_2020-02-14_09-57-16/  -P``  
* Note that the ``-drive-server-side-across-configs`` flag is vital! Without it you will be downloading and then reuploading instead of using google's servers to transfer everythin.
  
5) You can also do the same thing to transfer from your local computer, e.g.:  
  ``>> rclone copy /data/Rat615/Rat615_2020-02-14_09-57-16/ diba_teamdrive:/Nat/Rat615/Rat615_2020-02-14_09-57-16/  -P``
  
6) Once you are done, you need to do a final check for file integrity to make sure nothing got corrupted along the way:
  ``>>rclone check (your_drive_name_here):/path_to_folder (team_drive_name_here):/path_to_teamdrive_folder``  
If you see no errors, you are good to do. If you do see an error, you can figure out exactly which files don't match by running the same command with the ``-vv`` flag and looking for and ``ERROR`` messages:
  ``>>rclone check (your_drive_name_here):/path_to_folder (team_drive_name_here):/path_to_teamdrive_folder -vv``  
* Note that rclone should do this along the way and alert you if a file doesn't transfer properly, but better safe than sorry!  
  
**BIG KNOWN ISSUE**: Google drive has an unwritten 750GB/day per user limit on server side data transfers, which means you likely can't transfer all your recordings to the shared drive in one fell swoop. So, make sure you upload to your personal drive and then rclone copy to the team drive IMMEDIATELY after a recording is finished!