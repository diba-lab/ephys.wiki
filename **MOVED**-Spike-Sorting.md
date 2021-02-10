To perform spike sorting you need to 1) run an automated clustering program (e.g. klustakwik or Spyking Circus) and then 2) check the results in Phy and perform manual clustering, if necessary.  See [this page](https://phy.readthedocs.io/en/latest/sorting_user_guide/#a-typical-approach-to-manual-clustering) for a great reference on how to manually cluster.  

## Spyking Circus ##
## Installation
SpyKING Circus has fairly good documentation: https://spyking-circus.readthedocs.io/en/latest/index.html
### Using Conda
    `wget https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh `<br/>
`bash Miniconda-latest-Linux-x86_64.sh `<br/>
`conda create -n circus python=3.6` <br/>
`conda activate circus `<br/>
 `(circus) >> conda install -c conda-forge -c anaconda -c spyking-circus spyking-circus`<br/>

```diff
-! WARNING: To run smoothly SpyKING circus will OVERWRITE your .dat file.
- Make sure you have it backed up!
```

Prior to running script, you will need 
1) a .prb file detailing your probes geometry. [Here's a sample .prb file](https://github.com/diba-lab/ephys/tree/master/SpikeSorting/spyking_circus/Buz64Buz32.prb) for a recording with a Buzsaki32 and a Buzsaki64 probe. [Here's another](https://github.com/diba-lab/ephys/tree/master/SpikeSorting/spyking_circus/MINT32sorted.prb) for a 32-channel MINT uLED probe. [Masmanidis probe](https://github.com/diba-lab/ephys/blob/master/SpikeSorting/spyking_circus/masmanidis32.prb) for 32-channels, one shank.
2) a .params file setting parameters for spikesorting. Here's [a sample params file from Nat](https://github.com/diba-lab/ephys/tree/master/SpikeSorting/spyking_circus/MINT32sorted.params) for a 32-channel MINT uLED probe. Here's [Kamran's default config.params file](https://github.com/diba-lab/ephys/blob/master/SpikeSorting/spyking_circus/config.params). A sample param-file used in [Masmanidis Probes](https://github.com/diba-lab/ephys/blob/master/SpikeSorting/spyking_circus/merged_2019-Dec-23__05-00-08_18-27-11.params)

[A sample shell script](https://github.com/diba-lab/ephys/blob/master/SpikeSorting/spyking_circus/spykingloop.sh)
## Removing noise clusters
* If you have a lot of artifacts of noisy clusters in your data, it is recommended that you use 
`circus-gui-matlab path/mydata.dat`
to remove (`Kill Template`) those obvious noise clusters. This will help exporting and clustering data run easier, using less memory. But keep in mind that it may affect your 'mua' estimates down the line. 
`Save` will save these as a separate "-1" files in the folder with the .hdf5 files.
* To export the matlab-gui edited clusters to phy, you will need to specify `spyking-circus path/mydata.dat -e 1 -m converting` 
* Note that you can modify the matlab-gui by editing SortingGUI.m (use which command in matlab to find the folder). I prefer to set MaxDelay=25 (rather than the default 50). Bin size = 1 can be set in the gui itself.



## Exporting data for Phy
`spyking-circus path/mydata.extension -m converting -c N` <br/>



## Some key parameters in the .params file
`overwrite      = True` Seems to run better with overwrite, but make sure your dat file is backed up!

`radius         = 40` (in .prb file or .params file). The radius is the distance of signals that you **definitely** want included in the template, even if no spikes were detected there. Some set this to the maximum radius a signal can be detected, but since Spyking Circus automatically includes any channels with signal > threshold, a shorter radius seems to be more appropriate and make things run faster.  

`N_t            = 1.5` The default value of 3 ms is unnecessarily high and will slow things down.  

`peaks          = both` Some spikes are detected as positive peaks. 

`nb_repeats     = 10` for longer files, it's better to set this to a larger value. It doesn't actually slow things down much but makes sure fewer spikes are missed.

`cut_off = 300, auto` If you have some unusual artefacts, you can increase the filter to 500 Hz. <br/>

`auto_mode     = 0.9` By default S.C. is a bit overagressive in merging templates. It's currently easier to merge offline than split offline, so a more conservative initial merge is preferrable. My impression (KD) is that this is the single most relevant parameter. I haven't tried all combinations but even with `cc_overlap = 0.75` merging was more conservative when auto_mode was increased. <br/>

## Issues
* `Step "clustering" failed for reason Command '['mpiexec', '-np', '8', 'spyking-circus-subtask', 'clustering',... `<br/>
We seem to see this error when we put different shanks in different spikegroups. Having just one spikegroup solves this issue.  
* Spyking-circus can get some not so clean refractory periods that go away when you manually remove spikes outside the main cluster.  Is the best method to tweak parameters to make spyking-circus conservative and then deal with merging afterward?
* In .params file when you select `export_pcs = "some"`, it only export the PCs for a fixed number of spikes randomly selected within each cluster. The default value is fixed to 500. So it means that you'll have at max 500*nb_clusters PCs. This is not ideal for long recordings and affects Phy visaualization (refer to the figure below). So use `export_pcs = all`. ([#249](https://github.com/spyking-circus/spyking-circus/issues/249))
* If using `export_pcs = all` leads to memory error, then use `circus-gui-matlab` to delete noisy templates. This will significantly reduce the number of features/templates and the size of exported data.
* Setting `sparse_export  = False` solves the problem described in the issue [#1014](https://github.com/cortex-lab/phy/issues/1014), and also in [#938](https://github.com/cortex-lab/phy/issues/938).