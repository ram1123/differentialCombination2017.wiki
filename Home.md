## Documentation for the differential combination HIG-17-028

This documentation is meant to show which commands to use to regenerate the results of HIG-17-028.
This is not an *actual* documentation of the code in the usual sense of the word; it's merely a set of instructions.
The explanation contained in this document refers only to how to use the code; for the underlying physics, the reader is referred to the [paper](https://arxiv.org/abs/1812.06504), the [CADI line](http://cms.cern.ch/iCMS/analysisadmin/cadilines?line=HIG-17-028) and the [analysis note](http://cms.cern.ch/iCMS/jsp/db_notes/noteInfo.jsp?cmsnoteid=CMS%20AN-2017/244).

The necessary input from the experimental side (the individual decay channels) and the theoretical side (the cross section predictions) are all contained in the following repository:

https://github.com/tklijnsma/input-diffcomb-HIG17028

The full set of workspaces, scans and plots is saved in a `.tar.gz` on the PSI T3 SE.
The command to download it is:

`gfal-copy root://t3dcachedb.psi.ch//pnfs/psi.ch/cms/trivcat/store/user/tklijnsm/differentials-archive/differentialcombination-hig17028.tar.gz .`
