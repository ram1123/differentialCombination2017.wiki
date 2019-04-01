## Get the preprocessed datacards

All the input and processed `.txt` datacards are stored in a separate repository:

`git clone git@github.com:tklijnsma/input-diffcomb-HIG17028.git suppliedInput`

The datacards contained in here are the ones used for the final results in HIG-17-028.
The rest of this page concerns the necessary steps to recreate them.


## Preprocessing datacards

The scripts responsible for the datacard preprocessing are all contained in `datacard_preprocessing.py`.

For the hgg datacards, the process names don't quite follow the conventions (see the conventions twikis [here](https://twiki.cern.ch/twiki/bin/view/CMS/HiggsWG/HiggsCombinationConventions) and [here](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsWG/HiggsDifferentialConventions)).
To rename the processes, do:

`python test.py rename_processes_hgg_pth_ggH`

This takes the raw hgg input, `suppliedInput/fromVittorio/pT_newBins_Feb28/Datacard_13TeV_differential_PtGghPlusHxNNLOPS_newBins.txt`, and creates a new file `suppliedInput/fromVittorio/pT_newBins_Feb28/Datacard_13TeV_differential_PtGghPlusHxNNLOPS_newBins_renamedProcesses.txt` with the process names replaced.

For the hzz datacards, the processes need to be renumbered. Each process in the `.txt` datacard gets an integer, and somewhere in the combine code a distinction between signal and background processes is made based on the sign of said integer.
In order for the hzz datacards to work in the combination, run the following:

```
python test.py --renumber_processes_hzz_pth_ggH
python test.py --renumber_processes_hzz_pth_smH
```

All the output files should have already been present in the the `suppliedInput` directory.
You can check whether any changes were made to the files by running these commands---there shouldn't have been any.

The renaming commands for the other datacards are:

```
python test.py --rename_processes_hgg_njets
python test.py --rename_processes_hgg_ptjet
python test.py --rename_processes_hgg_rapidity
python test.py --rename_processes_hgg_INC
```