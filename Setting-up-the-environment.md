## Introduction

The code base was developed fully in CMSSW_7_4_7, ROOT version 6.02/05.
bla
bla



## Setting up


```cmsrel CMSSW_7_4_7
cd CMSSW_7_4_7/src
cmsenv

git clone git@github.com:tklijnsma/CombineHarvester.git

git clone git@github.com:tklijnsma/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git checkout forDifferentials2017

cd test
git clone git@github.com:tklijnsma/differentialCombination2017.git```