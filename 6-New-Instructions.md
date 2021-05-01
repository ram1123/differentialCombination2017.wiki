# Setting up

```bash
# Setting up CMSSW
cmsrel CMSSW_10_2_13
cd CMSSW_10_2_13/src
cmsenv

# Clone the modified repositories of CombineHarvester and Combine
git clone git@github.com:ram1123/CombineHarvester.git -b DifferentialXS

git clone git@github.com:ram1123/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit -b DifferentialXS_dev2021

# Clone the main differentials code in the HiggsAnalysis/CombinedLimit/test directory
cd $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit/test
git clone git@github.com:ram1123/differentialCombination2017.git -b DifferentialXS_dev2021
cd $CMSSW_BASE/src
scramv1 b -j 8
```

## Get the preprocessed datacards

All the input and processed `.txt` datacards are stored in a separate repository:

```bash
cd $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit/test/differentialCombination2017
git clone git@github.com:ram1123/input-diffcomb-HIG17028.git suppliedInput
```

# Preprocessing datacards

For the hzz datacards, the processes need to be renumbered. Each process in the `.txt` datacard gets an integer, and somewhere in the combine code a distinction between signal and background processes is made based on the sign of said integer.
In order for the hzz datacards to work in the combination, run the following:

```bash
python test.py --renumber_processes_hzz_pth_ggH
python test.py --renumber_processes_hzz_pth_smH
```


# T2WS for differential cross sections

```bash
python test.py --njets_t2ws --hzz
python test.py --rapidity_t2ws --hzz
python test.py --ptjet_t2ws --hzz
```

# T2WS for interpretations

In this case, the `.root` output will need to contain the full parametric form of the coupling variations calculated by the theorists.
The yield parameters introduced before will instead have to be the parametrization, and the parameters of interest in the fit will be the couplings.
The implementation is contained in `physicsModels/CouplingModel.py`.
Disclaimer: This piece of the code is messy.
The philosophy of the code was to implement the parametrization in the `HiggsAnalysis.CombinedLimit.PhysicsModel` class that other `t2ws` models use, but throughout the development of the model it became clear that this way of constructing the model is not as flexible as one might wish.
In hindsight, I highly recommend doing the whole parametrization business on the python side, and simply import the final expressions only in the model; e.g. something like:

## Creating readable theory files

The theorists supply their calculations in rather arbitrary formats.
The repository contains interpreters which parse the theorist calculations into a common format which can be used in the `t2ws` model.

### kb/kc variations

Creation of the formatted theory files is done via:

```bash
python test.py --make_theory_files_Yukawa
```

which creates files in `out/theories_(DATE)_yukawa_summed` that correspond to the final to-be-used files, formatted in a simple way.


## Creating the correlation matrix and bin-to-bin uncertainties

The scripts necessary to compute the correlation matrices is contained in `scalecorrelationmatrices.py`.

For the kb/kc variations, run

```bash
python test.py --yukawa_scalecorrelations --writefiles
```
, which creates `out/scalecorrelations_(DATE)_yukawa/corrmat_yukawa_yukawa.txt` and `out/scalecorrelations_(DATE)_yukawa/errors_yukawa_yukawa.txt`.


## The t2ws calls

The relevant scripts are contained in  `yukawa_t2ws.py`.

For kb/kc, assuming coupling-dependent branching ratios, use:
<!--
```bash
python test.py --t2ws_Yukawa_NOTscalingbbH_couplingdependentBRs
```
 -->

The full set of commands to create all the necessary workspaces are now listed. Warning; running any of these that contain the hgg datacard can take about 5 minutes to complete.

kb/kc:

```bash
# python test.py --t2ws_Yukawa_NOTscalingbbH_couplingdependentBRs
# python test.py --t2ws_Yukawa_NOTscalingbbH_floatingBRs
python test.py --t2ws_Yukawa_NOTscalingbbH_couplingdependentBRs --hzz
python test.py --t2ws_Yukawa_NOTscalingbbH_floatingBRs --hzz
```


# Scans for differential cross sections

```bash
# python test.py --pth_smH_scan --test --hzz
python test.py --njets_scan --hzz --test --debug --trace
python test.py --njets_scan --hzz --statonly --test --debug --trace

python test.py --ptjet_scan --hzz --test --debug --trace
python test.py --ptjet_scan --hzz --statonly --test --debug --trace
python test.py --rapidity_scan --hzz --test --debug --trace
python test.py --rapidity_scan --hzz --statonly --test --debug --trace
```

# Plots for differentials

The relevant scripts can be found in `differentials_plots.py`
The plotting commands are:

```bash
# python test.py --pth_smH_plot
# python test.py --pth_ggH_plot
python test.py --njets_plot --savepng --debug --trace
python test.py --ptjet_plot --savepng --debug --trace
python test.py --rapidity_plot --savepng --debug --trace
```

# Scans for the interpretation

```bash
python test.py --scan_yukawa_NONscalingbbH_floatingBRs --hzz --test --debug --trace
python test.py --scan_yukawa_NONscalingbbH_couplingdependentBRs --hzz --test --debug --trace
```

# Plots for the interpretation

The plotting commands are, for kb/kc:

```bash
python test.py --multicont_Yukawa_NONscalingbbH_floatingBRs --savepng --debug --trace
python test.py --multicont_Yukawa_NONscalingbbH_couplingdependentBRs --savepng --debug --trace
```
