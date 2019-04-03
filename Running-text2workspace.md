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




