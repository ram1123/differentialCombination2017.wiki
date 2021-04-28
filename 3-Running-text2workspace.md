# T2WS for differential cross sections

The module `differentials_scans.py` contains a bunch of scripts to generate the `.root` workspaces from the `.txt` datacards.
For example:

```bash
python test.py --pth_ggH_t2ws --combination
```

compiles a call to t2ws that looks as follows:

```bash
text2workspace.py
    suppliedInput/combination_pth_ggH_Mar01_xHNuisPar.txt
    -o /work/tklijnsm/differentialCombination2017/v6_clean1/CMSSW_7_4_7/src/HiggsAnalysis/CombinedLimit/test/differentialCombination2017/out/workspaces_Apr03/ws_pth_ggH_combination.root
    -P HiggsAnalysis.CombinedLimit.PhysicsModel:multiSignalModel
    --PO 'higgsMassRange=123,127'
    --PO 'map=.*/ggH_PTH_0_15:r_ggH_PTH_0_15[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_15_30:r_ggH_PTH_15_30[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_30_45:r_ggH_PTH_30_45[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_45_80:r_ggH_PTH_45_80[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_80_120:r_ggH_PTH_80_120[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_120_200:r_ggH_PTH_120_200[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_200_350:r_ggH_PTH_200_350[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_350_600:r_ggH_PTH_350_600[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_GT600:r_ggH_PTH_GT600[1.0,-1.0,4.0]'
```

The maps indicate that all processes `ggH_PTH_*` will be scaled with a specific `yield parameter`.
The yield parameter is the quantity which is, in the end, measured.

In the case of hzz, the maps need to look a little bit different, since multiple reconstructed-level bins need to be scaled with the same yield parameter.
Running

```bash
python test.py --pth_ggH_t2ws --hzz
```
yields:

```bash
text2workspace.py
    suppliedInput/fromDavid/PTH_Jan24_newBinning/ggH/hzz4l_comb_13TeV_xs_processesRenumbered_xHNuisPar.txt
    -o /work/tklijnsm/differentialCombination2017/v6_clean1/CMSSW_7_4_7/src/HiggsAnalysis/CombinedLimit/test/differentialCombination2017/out/workspaces_Apr03/ws_pth_ggH_hzz.root
    -P HiggsAnalysis.CombinedLimit.PhysicsModel:multiSignalModel
    --PO 'higgsMassRange=123,127'
    --PO 'map=.*/ggH_PTH_0_15:r_ggH_PTH_0_15[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_15_30:r_ggH_PTH_15_30[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_30_45:r_ggH_PTH_30_80[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_45_80:r_ggH_PTH_30_80[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_80_120:r_ggH_PTH_80_200[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_120_200:r_ggH_PTH_80_200[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_200_350:r_ggH_PTH_GT200[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_350_600:r_ggH_PTH_GT200[1.0,-1.0,4.0]'
    --PO 'map=.*/ggH_PTH_GT600:r_ggH_PTH_GT200[1.0,-1.0,4.0]'
```

Multiple gen-level processes are then scaled with the same yield parameters. This should only be done when hzz is used individually, and not in a combination.

The commands to generate the workspaces for the differential spectra are:

```bash
python test.py --pth_ggH_t2ws --combination
python test.py --pth_ggH_t2ws --combWithHbb
python test.py --pth_ggH_t2ws --hgg
python test.py --pth_ggH_t2ws --hzz
python test.py --pth_ggH_t2ws --hbb

python test.py --pth_smH_t2ws --combination
python test.py --pth_smH_t2ws --combWithHbb
python test.py --pth_smH_t2ws --hgg
python test.py --pth_smH_t2ws --hzz
python test.py --pth_smH_t2ws --hbb

python test.py --njets_t2ws --combination
python test.py --njets_t2ws --hgg
python test.py --njets_t2ws --hzz

python test.py --rapidity_t2ws --combination
python test.py --rapidity_t2ws --hgg
python test.py --rapidity_t2ws --hzz

python test.py --ptjet_t2ws --combination
python test.py --ptjet_t2ws --hgg
python test.py --ptjet_t2ws --hzz
```

Once again, `LatestPaths.py` contains paths to the workspaces used for HIG-17-028.
The actual files are supplied in the `/out` directory of the archived version of the analysis, `root://t3dcachedb.psi.ch//pnfs/psi.ch/cms/trivcat/store/user/tklijnsm/differentials-archive/differentialcombination-hig17028.tar.gz`.




# T2WS for interpretations

In this case, the `.root` output will need to contain the full parametric form of the coupling variations calculated by the theorists.
The yield parameters introduced before will instead have to be the parametrization, and the parameters of interest in the fit will be the couplings.
The implementation is contained in `physicsModels/CouplingModel.py`.
Disclaimer: This piece of the code is messy.
The philosophy of the code was to implement the parametrization in the `HiggsAnalysis.CombinedLimit.PhysicsModel` class that other `t2ws` models use, but throughout the development of the model it became clear that this way of constructing the model is not as flexible as one might wish.
In hindsight, I highly recommend doing the whole parametrization business on the python side, and simply import the final expressions only in the model; e.g. something like:

```bash
text2workspace.py
    datacard.txt
    -o out.root
    -P someGenericModel
    --PO 'expr: parametrization_0_15= 0.141*kb*kb + 0.853*kb*kc + ....'
```

(where `someGenericModel` will support the `expr:` syntax, which has to be built).

Regardless, this was not what was done, and what follows is the instructions to reproduce the workspaces for HIG-17-028.
The t2ws call will need a few input files, which must first be created. First, we need the theorists calculations (obviously), which requires some reformatting. Second we need the covariance matrix of the theory, which must be computed first.


## Creating readable theory files

The theorists supply their calculations in rather arbitrary formats.
The repository contains interpreters which parse the theorist calculations into a common format which can be used in the `t2ws` model.

### kb/kc variations

The kb/kc variations are included in the input repository:

```bash
ls suppliedInput/fromPier/
13tev-pth_quarkInduced_Aug04  histograms_ggH_May17
```

The calculations were split into quark-induced contributions (i.e. bbH, ttH, etc.) and gluon-induced contributions (i.e. ggH).
The gluon introduced contributions look e.g. as follows:

```bash
H125-LHC13-R04-MSbar-xmur025-xmuf025_-1_-10-xQ050-NNLO+NNLLmult.-1_-10.res
```

The part `xmur025` means the renormalization scale mu_R was set to 0.5 times its central value; likewise, `050` refers to the central scale, and `100` to twice the central scale, and `xmuf` refers to the factorization scale and `xQ` refers to the resummation scale.
The final two numbers of the file name correspond to the values of `kappac` and `kappab`, respectively, i.e. -1 and -10 in this particular example.

The actual cross section calculation per pt bin per variation is given in the file.
The theorists instruct us that the column titled `matched xs` is their final calculation (you can safely ignore the other columns in these files).

The quark-induced variations were calculated using other values for the bottom quark mass than the gluon induced contributions, and thus cannot be summed directly.
Instead one has to first transform these; for more details see the analysis note.

Creation of the formatted theory files is done via:

```bash
python test.py --make_theory_files_Yukawa
```

which creates files in `out/theories_(DATE)_yukawa_summed` that correspond to the final to-be-used files, formatted in a simple way.


### kt/cg/kb variations

kt/cg/kbkb/kc variations are included in the input repository:

```bash
ls suppliedInput/fromAgnieszka/
HRes_SMEFT_May16  SMEFTscaling_May16  SMhpt_Dec05  ScaleVarNNLO_Jul17  ratio400800_Dec05
```

The structure of which files contain what is mostly historic and rather illogical; the files correspond to coupling variations/scale variations/the SM, and are split in terms of low pt (<400) and high pt (400-800) contributions.
If you're interested, have a look at `differentials/theory/ctcg_interpreter.py`, which specifies exactly which file contains what.
The cross sections in the files are multiplied by the hgg branching fractions; one has to divide by the hgg branching fraction to get the actual cross sections back.

Run

```bash
python test.py --make_theory_ctcg_files
```
to create the theory files in `out/theories_(DATE)_tophighpt/`. This script contains all the necessary details, such as merging the low pt and high pt, fixing the problem with the hgg branching fraction, etc.



## Creating the correlation matrix and bin-to-bin uncertainties

The scripts necessary to compute the correlation matrices is contained in `scalecorrelationmatrices.py`.
For the kt/cg/kb variations, run:

```bash
python test.py --top_scalecorrelations --writefiles
```

which should create `out/scalecorrelations_(DATE)_tophighpt/corrmat_tophighpt_tophighpt.txt` and
`out/scalecorrelations_(DATE)_tophighpt/errors_tophighpt_tophighpt.txt`.
These files can then be used in the t2ws call.

Likewise, for the kb/kc variations, run

```bash
python test.py --yukawa_scalecorrelations --writefiles
```
, which creates `out/scalecorrelations_(DATE)_yukawa/corrmat_yukawa_yukawa.txt` and `out/scalecorrelations_(DATE)_yukawa/errors_yukawa_yukawa.txt`.



## The t2ws calls

The relevant scripts are contained in `top_t2ws.py` and `yukawa_t2ws.py`.

For kb/kc, assuming coupling-dependent branching ratios, use:

```bash
python test.py --t2ws_Yukawa_NOTscalingbbH_couplingdependentBRs
```

(automatically assumes the combination, supply `--hgg` or `--hzz` for the individual channels). You can safely ignore the `NOTscalingbbH` substring.
The compiled t2ws call should look somewhat like:

```bash
text2workspace.py
    suppliedInput/Yukawa_combination_pth_ggH_Mar08_xHNuisPar.txt
    -o /work/tklijnsm/differentialCombination2017/v6_clean1/CMSSW_7_4_7/src/HiggsAnalysis/CombinedLimit/test/differentialCombination2017/out/workspaces_Apr03/combination_Yukawa_reweighted_couplingdependentBRs.root
    -P physicsModels.CouplingModel:couplingModel
    --PO 'higgsMassRange=123,127'
    --PO linearTerms=True
    --PO splitggH=True
    --PO binBoundaries=0.0,15.0,30.0,45.0,80.0,120.0
    --PO SM=[kappab=1.0,kappac=1.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_1_kappac_1_muR_1_muF_1_Q_1.txt]
    --PO theory=[kappab=2.0,kappac=1.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_2_kappac_1_muR_1_muF_1_Q_1.txt]
    --PO theory=[kappab=2.0,kappac=-10.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_2_kappac_m10_muR_1_muF_1_Q_1.txt]
    --PO theory=[kappab=-2.0,kappac=-5.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_m2_kappac_m5_muR_1_muF_1_Q_1.txt]
    --PO theory=[kappab=-1.0,kappac=-10.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_m1_kappac_m10_muR_1_muF_1_Q_1.txt]
    --PO theory=[kappab=-1.0,kappac=-5.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_m1_kappac_m5_muR_1_muF_1_Q_1.txt]
    --PO theory=[kappab=0.0,kappac=1.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_0_kappac_1_muR_1_muF_1_Q_1.txt]
    --PO theory=[kappab=1.0,kappac=10.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_1_kappac_10_muR_1_muF_1_Q_1.txt]
    --PO SMXS_of_input_ws=12.158274514,12.6947320234,8.0889999211,9.15091631806,3.78165937525
    --PO correlationMatrix=out/scalecorrelations_Mar09/corrMat_yukawa.txt
    --PO theoryUncertainties=out/scalecorrelations_Mar09/errors_yukawa.txt
    --PO BRs_kappa_dependent=True
```

In some more detail:

* `--PO SM=[kappab=1.0,kappac=1.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_1_kappac_1_muR_1_muF_1_Q_1.txt]` is used to point to what the SM cross sections are according to the theorist calculation.
* `--PO theory=[kappab=2.0,kappac=-10.0,file=out/theories_Mar09_yukawa_summed/yukawa_summed_kappab_2_kappac_m10_muR_1_muF_1_Q_1.txt]` refer to the particular coupling variations.
* `--PO SMXS_of_input_ws=12.158274514,12.6947320234,8.0889999211,9.15091631806,3.78165937525` should contain the SM cross sections that were used to make the datacard. These will probably not be the same as the theorists calculation, and the model will include reweighting factors. These particular numbers were calculated by Vittorio, and should correspond to the NNLOPS cross section.
* `--PO linearTerms=True` means the parametrization also includes linear terms in kb and kc, effectively taking into account the interference with kt (but also fixing kt to 1.0).
* `--PO splitggH=True` tells the model to scale only processes ggH_PTH_XXX_YYY with the parametrization (which is the correct thing to do, the parametrization covers only ggH, so xH should be fixed and and a systematic uncertainty should be associated with it). The model expects processes to follow the naming convention ggH_PTH_XXX_YYY.
* `--PO binBoundaries=0.0,15.0,30.0,45.0,80.0,120.0` is the binning of the measurement, up to 120.0 (because after 120.0 the kb/kc calculations are not available).
* `--PO correlationMatrix=path/to/corrMat_yukawa.txt` and `--PO theoryUncertainties=path/to/errors_yukawa.txt` are, clearly, paths to the errors and correlation matrix.


The full set of commands to create all the necessary workspaces are now listed. Warning; running any of these that contain the hgg datacard can take about 5 minutes to complete.

kb/kc:

```bash
python test.py --t2ws_Yukawa_NOTscalingbbH_couplingdependentBRs
python test.py --t2ws_Yukawa_NOTscalingbbH_floatingBRs
python test.py --t2ws_Yukawa_NOTscalingbbH_couplingdependentBRs --hgg
python test.py --t2ws_Yukawa_NOTscalingbbH_floatingBRs --hgg
python test.py --t2ws_Yukawa_NOTscalingbbH_couplingdependentBRs --hzz
python test.py --t2ws_Yukawa_NOTscalingbbH_floatingBRs --hzz
```

kt/cg:

```bash
python test.py --t2ws_Top_scalingttH_couplingdependentBRs --combWithHbb
python test.py --t2ws_Top_scalingttH_floatingBRs_constrainedbbZZ --combWithHbb
python test.py --t2ws_Top_scalingttH_couplingdependentBRs --hgg
python test.py --t2ws_Top_scalingttH_floatingBRs_constrainedbbZZ --hgg
python test.py --t2ws_Top_scalingttH_couplingdependentBRs --hzz
python test.py --t2ws_Top_scalingttH_floatingBRs_constrainedbbZZ --hzz
```

kt/kb:


```bash
python test.py --t2ws_TopCtCb_scalingbbHttH_couplingdependentBRs --combWithHbb
python test.py --t2ws_TopCtCb_scalingbbHttH_floatingBRs_constrainedbbZZ --combWithHbb
python test.py --t2ws_TopCtCb_scalingbbHttH_couplingdependentBRs --hgg
python test.py --t2ws_TopCtCb_scalingbbHttH_floatingBRs_constrainedbbZZ --hgg
python test.py --t2ws_TopCtCb_scalingbbHttH_couplingdependentBRs --hzz
python test.py --t2ws_TopCtCb_scalingbbHttH_floatingBRs_constrainedbbZZ --hzz
```

The outputs one can find in e.g. `out/workspaces_(DATE)/combination_Yukawa_reweighted_couplingdependentBRs.root`.
Once again, `LatestPaths.py` contains paths to the workspaces used for HIG-17-028, and the actual files are supplied in the `/out` directory of the archived version of the analysis, `root://t3dcachedb.psi.ch//pnfs/psi.ch/cms/trivcat/store/user/tklijnsm/differentials-archive/differentialcombination-hig17028.tar.gz`.

