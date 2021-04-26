# Scans for differential cross sections

The relevant scripts are in `differentials_scans.py`.
The scans for the differential cross section are based on the `MultiDimFit` method of `combine`.
They are performed by scanning over one yield parameter at a time, while letting the other freely float in the fit (i.e. they are profiled).
This means that for the differential cross sections, one must submit one scan per bin of the observable.

Using the output `.root` workspaces from the previous section, one can submit scans using e.g.:

```bash
python test.py --pth_ggH_scan --test --combWithHbb
```

The `--test` prints only the scans to be submitted without actually submitting; I highly recommend *always* running first with `--test` and carefully check if everything looks as expected.
It is not fun waiting multiple days for a scan to be done, only to find out you used some wrong flag.


The example command above first performs a global best fit, profiling all yield parameters:

```bash
combine
    /work/tklijnsm/differentialCombination2017/v6_clean1/CMSSW_7_4_7/src/HiggsAnalysis/CombinedLimit/test/differentialCombination2017/out/workspaces_May17/ws_pth_ggH_combWithHbb.root
    -n _POSTFIT_ws_pth_ggH_combWithHbb
    -M MultiDimFit
    -m 125.0
    --cminDefaultMinimizerType Minuit2
    --cminDefaultMinimizerAlgo migrad
    --minimizerStrategy 2
    --minimizerTolerance 0.001
    --robustFit 1
    --minimizerAlgoForMinos Minuit2,Migrad
    --saveNLL
    --saveInactivePOI 1
    --floatOtherPOIs=1
    -P r_ggH_PTH_0_15 -P r_ggH_PTH_200_350 -P r_ggH_PTH_15_30 -P r_ggH_PTH_GT600 -P r_ggH_PTH_350_600 -P r_ggH_PTH_120_200 -P r_ggH_PTH_80_120 -P r_ggH_PTH_45_80 -P r_ggH_PTH_30_45
    --setPhysicsModelParameterRanges r_ggH_PTH_0_15=-1.0,6.0:r_ggH_PTH_200_350=-1.0,6.0:r_ggH_PTH_15_30=-1.0,6.0:r_ggH_PTH_GT600=-10.0,10.0:r_ggH_PTH_350_600=-10.0,10.0:r_ggH_PTH_120_200=-1.0,6.0:r_ggH_PTH_80_120=-1.0,6.0:r_ggH_PTH_45_80=-1.0,6.0:r_ggH_PTH_30_45=-1.0,6.0:qcdeff=0.001,8.0:r1p0=0.0,8.0:r2p0=0.0,8.0:r3p0=0.0,8.0:r0p1=0.0,8.0:r1p1=0.0,8.0:r2p1=0.0,8.0:r3p1=0.0,8.0
    --setPhysicsModelParameters r_ggH_PTH_0_15=1.0,r_ggH_PTH_200_350=1.0,r_ggH_PTH_15_30=1.0,r_ggH_PTH_GT600=1.0,r_ggH_PTH_350_600=1.0,r_ggH_PTH_120_200=1.0,r_ggH_PTH_80_120=1.0,r_ggH_PTH_45_80=1.0,r_ggH_PTH_30_45=1.0
    --saveWorkspace
```

The `--saveWorkspace` flag makes sure the bestfit is stored in a `.root` file: `out/Scan_Apr03_pth_ggH_combWithHbb/postfit_and_fastscan/higgsCombine_POSTFIT_ws_pth_ggH_combWithHbb.MultiDimFit.mH125.root`.
This command is run on the UI, as it is just one scan.

Once the bestfit is done, the program proceeds with the scans per bin. For example, the scan of the first pt bin looks as follows:

```bash
combineTool.py
    out/Scan_Apr03_pth_ggH_combWithHbb/postfit_and_fastscan/higgsCombine_POSTFIT_ws_pth_ggH_combWithHbb.MultiDimFit.mH125.root
    -n _SCAN_bPOI_r_ggH_PTH_0_15_ePOI_ws_pth_ggH_combWithHbb
    -M MultiDimFit
    -m 125.0
    --cminDefaultMinimizerType Minuit2
    --cminDefaultMinimizerAlgo migrad
    --minimizerStrategy 2
    --minimizerTolerance 0.001
    --robustFit 1
    --minimizerAlgoForMinos Minuit2,Migrad
    --saveNLL
    --saveInactivePOI 1
    --floatOtherPOIs=1
    -v -1
    --job-mode psi --task-name _SCAN_bPOI_r_ggH_PTH_0_15_ePOI_ws_pth_ggH_combWithHbb --sub-opts='-q short.q'
    -P r_ggH_PTH_0_15
    --setPhysicsModelParameterRanges r_ggH_PTH_0_15=-1.0,6.0:r_ggH_PTH_200_350=-1.0,6.0:r_ggH_PTH_15_30=-1.0,6.0:r_ggH_PTH_GT600=-10.0,10.0:r_ggH_PTH_350_600=-10.0,10.0:r_ggH_PTH_120_200=-1.0,6.0:r_ggH_PTH_80_120=-1.0,6.0:r_ggH_PTH_45_80=-1.0,6.0:r_ggH_PTH_30_45=-1.0,6.0:qcdeff=0.001,8.0:r1p0=0.0,8.0:r2p0=0.0,8.0:r3p0=0.0,8.0:r0p1=0.0,8.0:r1p1=0.0,8.0:r2p1=0.0,8.0:r3p1=0.0,8.0
    --algo=grid
    --points=100
    --snapshotName MultiDimFit
    --skipInitialFit
    --split-points 4
```

Note that `--job-mode psi` is only supported in the modified version of the `combineTool` (see the section on setting up the environment).
This scan then uses the bestfit from the previous step as input, and starting from there starts to scan over the yield parameter of the first bin.
In this case, the scan range is -1 to 6, with 100 scan points, and 4 points per job.
Similar commands are issued by the program for each of the pt bins.

Note that some of the `combine` flags may be unnecessary - some were shamelessly copied from the hbb analysis, and I have never managed to investigate how each flag individually helps (I think some of them even do nothing).

The full set of commands to repeat all the scans are:

```bash
python test.py --pth_smH_scan --test --hgg
python test.py --pth_smH_scan --test --hzz
python test.py --pth_smH_scan --test --hbb
python test.py --pth_smH_scan --test --combWithHbb

python test.py --pth_ggH_scan --test --combWithHbb
# Individual decay channels not performed

python test.py --njets_scan --test --hgg
python test.py --njets_scan --test --hzz
python test.py --njets_scan --test --combWithHbb

python test.py --ptjet_scan --test --hgg
python test.py --ptjet_scan --test --hzz
python test.py --ptjet_scan --test --combWithHbb

python test.py --rapidity_scan --test --hgg
python test.py --rapidity_scan --test --hzz
python test.py --rapidity_scan --test --combWithHbb
```

For the expected precision, simply add `--asimov` to the commands.
All scans are created in the `/out` directory.
Once again, `LatestPaths.py` contains paths to the scans used for HIG-17-028, and the actual files are supplied in the `/out` directory of the archived version of the analysis, `root://t3dcachedb.psi.ch//pnfs/psi.ch/cms/trivcat/store/user/tklijnsm/differentials-archive/differentialcombination-hig17028.tar.gz`.




# Scans for the interpretation


The relevant scripts are in `yukawa_scans.py` and `top_scans.py`. The relevant commands are for kb/kc:

```bash
python test.py --scan_yukawa_NONscalingbbH_floatingBRs --hgg --test
python test.py --scan_yukawa_NONscalingbbH_couplingdependentBRs --hgg --test
python test.py --scan_yukawa_NONscalingbbH_floatingBRs --hzz --test
python test.py --scan_yukawa_NONscalingbbH_couplingdependentBRs --hzz --test
python test.py --scan_yukawa_NONscalingbbH_floatingBRs --combination --test
python test.py --scan_yukawa_NONscalingbbH_couplingdependentBRs --combination --test
```

and for kt/cg/kb:

```bash
python test.py --scan_top_scalingttH_floatingBRs_constrainedbbZZ --hgg --test
python test.py --scan_top_scalingttH_couplingdependentBRs --hgg --test
python test.py --scan_top_scalingttH_floatingBRs_constrainedbbZZ --hzz --test
python test.py --scan_top_scalingttH_couplingdependentBRs --hzz --test
python test.py --scan_top_scalingttH_floatingBRs_constrainedbbZZ --combWithHbb --test
python test.py --scan_top_scalingttH_couplingdependentBRs --combWithHbb --test

python test.py --scan_topctcb_scalingbbHttH_floatingBRs_constrainedbbZZ --hgg --test
python test.py --scan_topctcb_scalingbbHttH_couplingdependentBRs --hgg --test
python test.py --scan_topctcb_scalingbbHttH_floatingBRs_constrainedbbZZ --hzz --test
python test.py --scan_topctcb_scalingbbHttH_couplingdependentBRs --hzz --test
python test.py --scan_topctcb_scalingbbHttH_floatingBRs_constrainedbbZZ --combWithHbb --test
python test.py --scan_topctcb_scalingbbHttH_couplingdependentBRs --combWithHbb --test
```

Once again, add `--asimov` to the command to run the expected.


Taking `python test.py --scan_yukawa_NONscalingbbH_couplingdependentBRs --combination --test` as an example, the first command that is ran is:

```bash
combine
    /work/tklijnsm/differentialCombination2017/v6_clean1/CMSSW_7_4_7/src/HiggsAnalysis/CombinedLimit/test/differentialCombination2017/out/workspaces_May30/combination_Yukawa_reweighted_couplingdependentBRs.root
    -n _POSTFIT_combination_Yukawa_reweighted_couplingdependentBRs
    -M MultiDimFit
    -m 125.0
    --cminDefaultMinimizerType Minuit2
    --cminDefaultMinimizerAlgo migrad
    --saveNLL
    --saveInactivePOI 1
    --floatOtherPOIs=1
    -P kappab -P kappac
    --setPhysicsModelParameterRanges kappab=-2.0,2.0:kappac=-8.0,8.0
    --setPhysicsModelParameters kappab=1.0,kappac=1.0
    --saveWorkspace
```

which once again creates the bestfit, and runs simply on the UI.
The next command is:

```bash
combine
    <output of bestfit>.root
    -n _FASTSCAN_combination_Yukawa_reweighted_couplingdependentBRs
    -M MultiDimFit
    -m 125.0
    --cminDefaultMinimizerType Minuit2
    --cminDefaultMinimizerAlgo migrad
    --saveNLL
    --saveInactivePOI 1
    --floatOtherPOIs=1
    -P kappab -P kappac
    --setPhysicsModelParameterRanges kappab=-2.0,2.0:kappac=-8.0,8.0
    --algo=grid
    --points=900
    --fastScan
    --snapshotName MultiDimFit
    --skipInitialFit
```

which runs with the `--fastScan` flag. This means `combine` will not attempt to profile the nuisance parameters. Of course this is not very realistic, but it can help reduce the scan time in the next steps.
If the likelihood of this fast scan is extremely unlikely, it will be excluded from the full, profiled scan.

The program then proceeds to create individual jobs based on the fast scan.
For example, the first job looks like:

```bash
combineTool.py
    <output of bestfit>.root
    -n _SCAN_combination_Yukawa_reweighted_couplingdependentBRs_0
    -M MultiDimFit
    -m 125.0
    --cminDefaultMinimizerType Minuit2
    --cminDefaultMinimizerAlgo migrad
    --saveNLL
    --saveInactivePOI 1
    --floatOtherPOIs=1
    --doPoints 0,1,2,3,4
    --job-mode psi --task-name _SCAN_combination_Yukawa_reweighted_couplingdependentBRs_0 --sub-opts='-q short.q'
    -P kappab -P kappac
    --setPhysicsModelParameterRanges kappab=-2.0,2.0:kappac=-8.0,8.0
    --algo=grid
    --points=900
    --snapshotName MultiDimFit
    --skipInitialFit

```

The flag `--doPoints 0,1,2,3,4` tells `combine` to do *exactly* these points of the grid, which in this example means the first five points of the 30x30 kb/kc grid.
The indices passed to `doPoints` are determined dynamically based on the fast scan; if a particular point was extremely unlikely in the fast scan, it is excluded from these commands.
The output of this particular job will be stored in `out/Scan_Yukawa_(DATE)_combination/higgsCombine_SCAN_combination_Yukawa_reweighted_nominal_(JOB NUMBER).MultiDimFit.mH125.root`.

It might very well be that a part of these jobs fail.
Rather than repeating the whole scan, it is more efficient to resubmit these jobs with less points per job.

The commands above also create 'jobmanager' files, which is a small tool I used to email myself whenever my jobs are finished. You can safely ignore any comments that are related to this.

Once again, `LatestPaths.py` contains paths to the scans used for HIG-17-028, and the actual files are supplied in the `/out` directory of the archived version of the analysis, `root://t3dcachedb.psi.ch//pnfs/psi.ch/cms/trivcat/store/user/tklijnsm/differentials-archive/differentialcombination-hig17028.tar.gz`.




