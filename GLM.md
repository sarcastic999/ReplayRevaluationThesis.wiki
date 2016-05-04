# Foreword
All GLM analyses were done using FSL, and the results are all located in the directory:

`/jukebox/norman/reprev/Eehpyoung/fsl`

Below lists relevant directories and what they contain. 
# evs
EV stands for "Explanatory Variables" and hosts all of the 3-column format regressors that FSL takes as input in its stats section. For a detailed explanation on the format of these text files, refer to FSL's guide on 3-column format.
### PPI
Contains EVs for PPI analyses. The filenames A and B are inspired from http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/PPIFAQ to compare reval against noreval conditions rather than baseline.
### rest
Contains EVs for rest periods. Each subject has 6 EVs for rest periods, so you must choose which to use. 4EVs are for each run, and denotes when the rest periods were for those runs. The file names for the runs indicate whether each run was a reval run or a noreval run. The other 2 EVs are for big4d of everything together. There is one EV for revaluation rest periods and one EV for no revaluation rest periods.
# feat
This directory contains the output from all FEAT analyses using FSL's FEAT tool. This is where you actually see the results from analyses.
### PPI

### big4d_pm
This directory contains GLM run on big4d data for reval > noreval. There are lot's of +'s for directory names, but here is what you need to know
* GROUP_LEVEL_ANALYSIS contains the group level analysis for all subjects (not including 10 and 24)
* newS1+.feat contains the first-level analysis for subject 1 (replace 1 with whichever subject).
### runs
Contains run-level feat for reval>noreval
# fsf
Contains the design files for feat
# pe_analysis
# rois
# runs_data
# scripts
# ts