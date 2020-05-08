Data shared in OpenEphys file formats should match its native directory structure shown below (folders in italics, minimum required files in bold, underlined files if you've got them):  

<ul>&#9660;<i>RatName_datestring_timestring_<b>*blockname*</b></i> 
 <ul><b>settings.xml<b></ul>
 <ul>&#9660;<i>experiment1_<b>*block1name*</b></i>
 <ul><b>sync_messages.txt, structure.oebin<b></ul>
  <ul>&#9658;<i>recording1</i></ul>
  <ul>&#9660;<i>recording2</i>
    <ul>&#9660;<i>continuous</i>
      <ul>&#9660;<i>Rhythm_FPGA-100.0</i>
       <ul>&#9658;<i>continuous<i>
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
 <ul>&#9658;<i>experiment2_<b>*block2name</b></i><font color="red"> (If you have multiple "experiment" folders, make it clear what each is in the spreadsheet. e.g. if you had to plug and unplug the cable and stopped the recording, note that. Alternatively, if experiment1 is pre-sleep and experiment2 is track running, either append "-pre" and "-track" to the folders or provide separate links to each experiment folder in spreadsheet)</font></ul>
</ul>

Still in progress...  

*blockname is optional but strongly recommended if you have multiple recording blocks in one day)