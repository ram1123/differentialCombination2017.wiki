# New Instructions

## Introduction

The code base was developed fully in CMSSW\_10\_2\_13, ROOT version 6.12/07.
It uses slightly modified versions of the [combine](https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit) tool and the [CombineHarvester](https://github.com/cms-analysis/CombineHarvester) tool, which are available as forked versions (see below).
The main analysis code is contained in this repository.
Inputs and results are made available via other channels.

The [combine](https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit) tool is modified to be able to compute the correlation matrix, and to scan specific points of a 2D grid.
<!-- The used version of combine is rather old, and for future work, it is recommended to upgrade to a newer version. -->

<!-- The [CombineHarvester](https://github.com/cms-analysis/CombineHarvester) tool is modified only very slightly in order to be able to deal with the `qsub` job submission command on the PSI T3. -->
<!-- On other platforms than the PSI T3, these modifications are unimportant. -->


## Setting up

On the PSI T3, the following is typically included in ones `.bashrc`:

```bash
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch/
source /cvmfs/cms.cern.ch/cmsset_default.sh
source /swshare/psit3/etc/profile.d/cms_ui_env.sh
```

A typical setup in order to run the code base could look as follows:

```bash
# Setting up CMSSW
cmsrel CMSSW_10_2_13
cd CMSSW_10_2_13/src
cmsenv

# Clone the modified repositories of CombineHarvester and Combine
git clone git@github.com:ram1123/CombineHarvester.git -b DifferentialXS

git clone git@github.com:ram1123/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git checkout DifferentialXS_dev2021

# Clone the main differentials code in the /test directory
cd test
git clone git@github.com:ram1123/differentialCombination2017.git
cd $CMSSW_BASE/src
scramv1 b -j 8
```

This script assumes you clone via `ssh`. I would recommend forking all the repositories linked here and replace the URLs in this script accordingly.

Note that some hardcoded paths in the code expect the package to be contained in the `/test` directory, although they could easily be modified.
And once all the code is in place, simply run `scram b`.
The rest of the TWiki assumes you will be working from the `$CMSSW_BASE/src/HiggsAnalysis/CombinedLimit/test` directory.

----
# OLD instructions

## Introduction

The code base was developed fully in CMSSW_7_4_7, ROOT version 6.02/05.
It uses slightly modified versions of the [combine](https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit) tool and the [CombineHarvester](https://github.com/cms-analysis/CombineHarvester) tool, which are available as forked versions (see below).
The main analysis code is contained in this repository.
Inputs and results are made available via other channels.

The [combine](https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit) tool is modified to be able to compute the correlation matrix, and to scan specific points of a 2D grid.
The used version of combine is rather old, and for future work, it is recommended to upgrade to a newer version.

The [CombineHarvester](https://github.com/cms-analysis/CombineHarvester) tool is modified only very slightly in order to be able to deal with the `qsub` job submission command on the PSI T3.
On other platforms than the PSI T3, these modifications are unimportant.


## Setting up

On the PSI T3, the following is typically included in ones `.bashrc`:

```bash
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch/
source /cvmfs/cms.cern.ch/cmsset_default.sh
source /swshare/psit3/etc/profile.d/cms_ui_env.sh
```

A typical setup in order to run the code base could look as follows:

```bash
# Setting up CMSSW
cmsrel CMSSW_7_4_7
cd CMSSW_7_4_7/src
cmsenv

# Clone the modified repositories of CombineHarvester and Combine
git clone git@github.com:tklijnsma/CombineHarvester.git

git clone git@github.com:tklijnsma/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git checkout forDifferentials2017

# Clone the main differentials code in the /test directory
cd test
git clone git@github.com:tklijnsma/differentialCombination2017.git
```

This script assumes you clone via `ssh`. I would recommend forking all the repositories linked here and replace the URLs in this script accordingly.

Note that some hardcoded paths in the code expect the package to be contained in the `/test` directory, although they could easily be modified.
And once all the code is in place, simply run `scram b`.
The rest of the TWiki assumes you will be working from the `$CMSSW_BASE/src/HiggsAnalysis/CombinedLimit/test` directory.