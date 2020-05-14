## Spyking Circus ##
## Installation
SpyKING Circus has fairly good documentation: https://spyking-circus.readthedocs.io/en/latest/index.html
### Using Conda
    `wget https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh `<br/>
`bash Miniconda-latest-Linux-x86_64.sh `<br/>
`conda create -n circus python=3.6` <br/>
`conda activate circus `<br/>
 `(circus) >> conda install -c conda-forge -c anaconda -c spyking-circus spyking-circus`<br/>

###  WARNING: To run smoothly SpyKING circus will OVERWRITE your .dat file. Make sure you have it backed up!

Prior to running script, you will need 
1) a .prb file detailing your probes geometry. Here's a sample .prb file.
2) a .params file setting parameters for spikesorting. Here's a sample .params file.





## Exporting data for Phy
`spyking-circus path/mydata.extension -m converting -c N` <br/>

## Most likely parameters to be used
`radius = 140` (in .prb file) <br/>
`cut_off = 300, auto` (in .params file)


## Issues
* `Step "clustering" failed for reason Command '['mpiexec', '-np', '8', 'spyking-circus-subtask', 'clustering',... `<br/>
If you saw this error when all shanks were in different spikegroups then group all the shanks into one spikegroup.  
* Spyking-circus can get some not so clean refractory periods that go away when you manually remove spikes outside the main cluster.  Is the best method to tweak parameters to make spyking-circus conservative and then deal with merging afterward?
* In .params file when you select `export_pcs = "some"`, it only export the PCs for a fixed number of spikes randomly selected within each cluster. The default value is fixed to 500. So it means that you'll have at max 500*nb_clusters PCs. This is not ideal for long recordings and affects Phy visaualization (refer to the figure below). So use `export_pcs = all`. ([#249](https://github.com/spyking-circus/spyking-circus/issues/249))