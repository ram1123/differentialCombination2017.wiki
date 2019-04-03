# T2WS for differential cross sections

The module `differentials_scans.py` contains a bunch of scripts to generate the `.root` workspaces from the `.txt` datacards.
For example:

`python test.py --pth_ggH_t2ws --combination`

compiles a call to t2ws that looks as follows:

```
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
Running `python test.py --pth_ggH_t2ws --hzz` yields:

```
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

```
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






# T2WS for interpretations

In this case, the `.root` output will need to contain the full parametric form of the coupling variations calculated by the theorists.
The yield parameters introduced before will instead have to be the parametrization, and the parameters of interest in the fit will be the couplings.
The implementation is contained in `physicsModels/CouplingModel.py`.
Disclaimer: This piece of the code is messy.
The philosophy of the code was to implement the parametrization in the `HiggsAnalysis.CombinedLimit.PhysicsModel` class that other `t2ws` models use, but throughout the development of the model it became clear that this way of constructing the model is not as flexible as one might wish.
In hindsight, I highly recommend doing the whole parametrization business on the python side, and simply import the final expressions only in the model; e.g. something like:

```

```

## Creating readable theory files

The theorists supply their calculations in rather arbitrary formats.
The kb/kc variations are included in the input repository:

```
ls suppliedInput/fromPier/
13tev-pth_quarkInduced_Aug04  histograms_ggH_May17
```

The calculations were split into quark-induced contributions (i.e. bbH, ttH, etc.) and gluon-induced contributions (i.e. ggH).
The gluon introduced contributions look e.g. as follows:

```
H125-LHC13-R04-MSbar-xmur025-xmuf025_-1_-10-xQ050-NNLO+NNLLmult.-1_-10.res
```

The part `xmur025` means the renormalization scale mu_R was set to 0.5 times its central value; likewise, `050` refers to the central scale, and `100` to twice the central scale, and `xmuf` refers to the factorization scale and `xQ` refers to the resummation scale.
The final two numbers of the file name correspond to the values of `kappac` and `kappab`, respectively, i.e. -1 and -10 in this particular example.

The actual cross section calculation per pt bin per variation is given in the file.
The theorists instruct us that the column titled `matched xs` is their final calculation (you can safely ignore the other columns in these files).


