Data recorded in OpenEphys can be shared in its native directory structure shown below (<i>folders</i> in italics, <b>minimum required files</b> in bold). Alternatively, you can share everything in one folder as long as you include all the <b>required</b> files listed below:  

<ul>&#9660;<i>RatName_datestring_timestring_<b>*blockname*</b></i> 
 <ul><b>settings.xml<b></ul>
 <ul>&#9660;<i>experiment1_<b>*block1name*</b></i>
 <ul><b>sync_messages.txt, structure.oebin<b></ul>
  <ul>&#9658;<i>recording1</i></ul>
  <ul>&#9660;<i>recording2</i>
    <ul>&#9660;<i>continuous</i>
      <ul>&#9660;<i>Rhythm_FPGA-100.0</i>
       <ul>&#9658;<i>continuous</i>
        <ul><b>continuous.dat, timestamps.npy</b></ul>
       </ul>
      </ul>
     </ul>
     <ul>&#9660;<i>events</i>
      <ul>&#9660;<i>Rhythm_FPGA-100.0</i>
       <ul>&#9658;<i>TTL_1</i>
        <ul><b>channels.npy, channel_states.npy, timestamps.npy, full_words.npy<b></ul>
       </ul>
     </ul>
    </ul>
   </ul>
  </ul>
 <ul>&#9658;<i>experiment2_<b>*block2name*</b></i> </ul>
</ul>

*<b>blockname</b> and <b>blockname1, blockname2</b>, etc. are used to clearly identify the block (e.g. <b>PRE</b>-sleep, <b>TRACK</b>, <b>POST</b>-sleep, <b>OCT</b>opamine, <b>ROL</b>ipram, etc.) of each experiment when there are multiple different recordings that happen on the same day. They are not required if you have only one session in that folder.  They ARE required if you have multiple sessions. 
  
  e.g. if Utku recorded both pre-sleep, then stopped the recording, and then put the animal on the track and started recording again for animal AG on December 22, 2019 starting at 4:01:10am, he would label as follows:  AG_2019-12-22_04-01-10_PRE_TRACK(top level folder), experiment1_PRE, experiment2_TRACK.  He would then provide a separate link to each folder (experiment1_PRE and experiment2_TRACK) in the spreadsheet.