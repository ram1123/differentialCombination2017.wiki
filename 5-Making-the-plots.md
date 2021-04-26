# Plots for differentials

The relevant scripts can be found in `differentials_plots.py`
The plotting commands are:

```bash
python test.py --pth_smH_plot
python test.py --pth_ggH_plot
python test.py --njets_plot
python test.py --ptjet_plot
python test.py --rapidity_plot
```

The plotting scripts run directly on the output `.root` files from the scans.
The scans per yield parameter (which look like parabolas, approximately) are compiled based on the `.root` files, the uncertainties are extracted, and the results per decay channel are put in one plot.
The plotting scripts have become quite messy due to continuously changing requirements; I would recommend using these scripts as an example, but rather build your own scripts for future analyses.


# Plots for the interpretation

The relevant scripts can be found in `top_plots.py` and `yukawa_plots.py`.
The plotting commands are, for kb/kc:

```bash
python test.py --multicont_Yukawa_NONscalingbbH_floatingBRs
python test.py --multicont_Yukawa_NONscalingbbH_couplingdependentBRs
```

and for kt/cg/kb:

```bash
python test.py --multicont_Top_scalingttH_couplingdependentBRs
python test.py --multicont_Top_scalingttH_floatingBRs_constrainedbbZZ
python test.py --multicont_ktkb_scalingbbHttH_couplingdependentBRs
python test.py --multicont_ktkb_scalingbbHttH_floatingBRs_constrainedbbZZ
```

Once again these scripts take the raw scan output as `.root` files and compile them into a coupling_x/coupling_y grid with the likelihood on the z-axis.
It then finds the 1-sigma and 2-sigma contours with the ROOT contour algorithms, and puts it all into one plot.
There are many details included, mostly to filter out bad scan results and to get proper contour drawing.
The final 2D grid is splined, so that resulting plot shows a smooth color as a background.

All the plots can also be found in the the archived version of the analysis, `root://t3dcachedb.psi.ch//pnfs/psi.ch/cms/trivcat/store/user/tklijnsm/differentials-archive/differentialcombination-hig17028.tar.gz`.
