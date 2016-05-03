# Foreword
All GLM analyses were done using FSL. Below lists the directories and what they contain.
# brain_volumes
Contains volumes for each subject.
### mni_space
Contains run-level brain volume data for each subject that has been registered to MNI space
### restOnly
Contains a concatenated version of all rest periods across all four runs. The volumes are concatenated from run 1 to run 4 in that order. noshift contains the brain data that simply takes the onset and duration of each rest period and concatenates those volumes. 3shifted is when the brain volumes are shifted 3TRs so that the volumes are extracted 3TRs after onset. This is useful for comparing against MVPA data, where the TRs are shifted by 3.
## revalRestOnly
Same as restOnly, except only the revaluation rest periods are concatenated.
# evs
EV stands for "Explanatory Variables" and hosts all of the 3-column format regressors that FSL takes as input in its stats section. For a detailed explanation on the format of these text files, refer to FSL's guide on 3-column format.
## PPI
Contains EVs for PPI analyses. The filenames A and B are inspired from http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/PPIFAQ to compare reval against noreval conditions rather than baseline.
## loc2
Contains EVs for localizer 2, with regressors for all rest periods (allrests), rest periods after scenes(scenerest), rest periods after faces (facerest), scene stimuli (scene), face stimuli (face).
## phase2
Contains EVs for phase2 when subjects receive reward (Rewards.txt), when subjects are in phase 2 (phase2.txt), and predictions errors for each reward (PE.txt, do not use, this has been replaced by Ross's more accurate measures).
## rest
Contains EVs for rest periods. Each subject has 6 EVs for rest periods, so you must choose which to use. 4EVs are for each run, and denotes when the rest periods were for those runs. The file names for the runs indicate whether each run was a reval run or a noreval run. The other 2 EVs are for big4d of everything together. There is one EV for revaluation rest periods and one EV for no revaluation rest periods.
# feat
This directory contains the output from all FEAT analyses using FSL's FEAT tool. This is where you actually see the results from analyses.
## PPI
## big4d_pm
This directory contains GLM run on big4d data for reval > noreval. There are lot's of +'s for directory names, but here is what you need to know
* GROUP_LEVEL_ANALYSIS contains the group level analysis for all subjects (not including 10 and 24)
* newS1+.feat contains the first-level analysis for subject 1 (replace 1 with whichever subject).
## loc2
This directory contains localizer 2 analyses
## prediction_error
This directory uses old prediction errors, which are not as accurate as Ross's so disregard
## runs

# fsf
# glm
# lc_brains
# pe_analysis
# rois
# runs_data
# scripts
# structural_brains
# ts