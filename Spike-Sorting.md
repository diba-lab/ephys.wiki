# Spyking Circus
## Installation
* ### Using Conda
    `wget https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh `<br/>
`bash Miniconda-latest-Linux-x86_64.sh `<br/>
`conda create -n circus python=3.6` <br/>
`conda activate circus `<br/>
 `(circus) >> conda install -c conda-forge -c anaconda -c spyking-circus spyking-circus`<br/>

## Exporting data for Phy
`spyking-circus path/mydata.extension -m converting -c N` <br/>

## Most likely parameters to be used
`radius = 140` (in .prb file) <br/>
`cut_off = 300, auto` (in .params file)


## Issues
* `Step "clustering" failed for reason Command '['mpiexec', '-np', '8', 'spyking-circus-subtask', 'clustering',... `<br/>
This happens when multiple shanks are being spikesorted together by putting in different spikegroups. A workaround is to group all the shanks into one spikegroup.