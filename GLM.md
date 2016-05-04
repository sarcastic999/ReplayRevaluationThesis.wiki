# Foreword
All GLM analyses were done using FSL, and the results are all located in the directory:

`/jukebox/norman/reprev/Eehpyoung/fsl`

# Q: Where can I find the GLM results for Reval > No Reval?
A: /jukebox/norman/reprev/Eehpyoung/fsl/feat/big4d_pm/GROUP_LEVEL_ANALYSIS is the group level analysis/cope3.feat
* cope1:Reval
* cope2: No Reval
* cope3:Reval > No Reval
* cope4: No Reval > Reval
* cope5: Reval Modulated by Reval Score
* cope6: No Reval Modulated by Reval Score
* cope7: cope3 masked be cope5
* cope8: cope4 masked by cope6

# Q: Where can I find first-level PPI for different seeds for different runs for each subject?
A: /jukebox/norman/reprev/Eehpyoung/fsl/feat/PPI/runs/rest/spock
* cope1: psychological = rest period regressor
* cope2: physical = seed timeseries
* cope3: PPI = interaction between cope1 and cope2
* cope4: Negative interaction

# Q: Where can I find the ROI masks and the timeseries that was used to generate those PPI results?
A:
ROIs
* /jukebox/norman/reprev/Eehpyoung/fsl/rois/PPI_rois/custom
* /jukebox//norman/reprev/Eehpyoung/fsl/rois/PPI_rois/ppi_hipp_cope3


Timeseries (assuming subject 1 run 1)
* /jukebox/norman/reprev/Eehpyoung/fsl/ts/newS1/run1

# Q: Okay but those are in MNI space. Where are the subject-space rois?
A: In the same folders, go to the directory "downsampled"

# Q: It's still not clear to me how you generated these PPI results
A: You can look at the design.fsf in the feat directory, which has the configurations used to run the analysis for example: 
`/jukebox/norman/reprev/Eehpyoung/fsl/feat/PPI/runs/rest/spock/1_1cope3_BA10.feat`

# Q: There are a lot of other folders in `/jukebox/norman/reprev/Eehpyoung/fsl` and I want to know what they mean
A: Below lists relevant directories and what they contain. 
## evs
EV stands for "Explanatory Variables" and hosts all of the 3-column format regressors that FSL takes as input in its stats section. For a detailed explanation on the format of these text files, refer to FSL's guide on 3-column format.
### PPI
Contains EVs for PPI analyses. The filenames A and B are inspired from http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/PPIFAQ to compare reval against noreval conditions rather than baseline.
### rest
Contains EVs for rest periods. Each subject has 6 EVs for rest periods, so you must choose which to use. 4EVs are for each run, and denotes when the rest periods were for those runs. The file names for the runs indicate whether each run was a reval run or a noreval run. The other 2 EVs are for big4d of everything together. There is one EV for revaluation rest periods and one EV for no revaluation rest periods.
## feat
This directory contains the output from all FEAT analyses using FSL's FEAT tool. This is where you actually see the results from analyses.
### PPI
Subject-level PPIs obtained through big4d datasets are located in /jukebox/norman/reprev/Eehpyoung/fsl/feat/PPI
Run-level PPIs are deeper in the directory /jukebox/norman/reprev/Eehpyoung/fsl/feat/PPI/runs/rest/spock
### big4d_pm
This directory contains GLM run on big4d data for reval > noreval. There are lot's of +'s for directory names, but here is what you need to know
* GROUP_LEVEL_ANALYSIS contains the group level analysis for all subjects (not including 10 and 24)
* newS1+.feat contains the first-level analysis for subject 1 (replace 1 with whichever subject).
### runs
Contains run-level feat for reval>noreval
## fsf
This folder contains all the design files that was used to generate all the results in the feat directory.
## pe_analysis
PE stands for parameter estimate. These values were extracted using featquery from the feat directory so that the values can be plotted against revaluation scores to see if the parameter estimates are correlated with the reval scores.
## rois
Contains ROI masks, with subdirectories denoting which analyses used which masks.
## ts
Stands for Timeseries and hosts timeseries data needed for the physical portion of PPI analyses.