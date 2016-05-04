# Getting Started
The best place to start is mvpa/reval_noreval_noise_nonoise_classifier_Rplot.m. This is a top-level code that loops through different parameter combinations (See parameters) for MVPA, runs MVPA if it hasn't been run yet, loads the MVPA results, and plots them. Each different parameter combination may invoke different matlab subroutines, and those subroutines are named appropriately, such as mvpa_Loc1XRest_Face_Scene.m for MVPA that trains on Localizer 1 and Tests of Rest data using Face and Scene masks.

# Scenario 1
Let's say you want to plot Mean Reval Score VS MVPA decoding for S1, training on Localizer 1 with Logistic Regression Penalty 30, and decoding rest period data. Open up reval_noreval_noise_nonoise_classifier_Rplot.m and set the environment variables to the following:

```    %% MODIFY THE ENV BELOW AS NEEDED```
    ```test_aggregation_methods = [5]; % see load_aggregation_methods.m```
    ```test_classifiers = [6]; % see load_classifiers.m```
    ```setenv('SGE_LOCALIZER', LOCALIZER_OPTIONS{1}); % required, choices: 1, 2, 12, 21```
    ```setenv('SGE_ROI', 'FFA_PPA'); % required, choices: FFA_PPA```
    ```setenv('LOC2TRSHIFT', TRSHIFT_OPTIONS{2}) % optional, default:3, choices: 2, 3```
    ```setenv('LOC2TR', TRSELECT_OPTIONS{2}); % optional, default:'3', choices: 2, 3```
    ```setenv('SGE_DATARANGE', DATARANGE_OPTIONS{1}); % required, choices: REST, MINIREST1, MINIREST2, MINIREST3,  ALLPHASE2, PHASE2NOREST,```
    ```setenv('SGE_DATA_PRUNING', DATA_PRUNING_OPTIONS{1}); % optional, default: '', choices: 'REST_TRUNCATE_1', 'REST_TRIM_5', 'REST_TRIM_AND_TRUNCATE'```
    ```setenv('SGE_DATAPATH', '/usr/people/erhee/thesis/mvpa'); % optional```
    ```%% END ENV```


# Scenario 2
Let's say you want to plot Mean Reval Score VS MVPA decoding for S2, training on Localizer 1, train with SVM with Linear Kernel and Cost 1, and decoding rest period data but discarding the first 5 TRs and last 1 TR for each minirest. Open up reval_noreval_noise_nonoise_classifier_Rplot.m and set the environment variables to the following:

    %% MODIFY THE ENV BELOW AS NEEDED
    test_aggregation_methods = [6]; % see load_aggregation_methods.m
    test_classifiers = [9]; % see load_classifiers.m
    setenv('SGE_LOCALIZER', LOCALIZER_OPTIONS{1}); % required, choices: 1, 2, 12, 21
    setenv('SGE_ROI', 'FFA_PPA'); % required, choices: FFA_PPA
    setenv('LOC2TRSHIFT', TRSHIFT_OPTIONS{2}) % optional, default:3, choices: 2, 3
    setenv('LOC2TR', TRSELECT_OPTIONS{2}); % optional, default:'3', choices: 2, 3
    setenv('SGE_DATARANGE', DATARANGE_OPTIONS{1}); % required, choices: REST, MINIREST1, MINIREST2, MINIREST3,  ALLPHASE2, PHASE2NOREST,
    setenv('SGE_DATA_PRUNING', DATA_PRUNING_OPTIONS{4}); % optional, default: '', choices: 'REST_TRUNCATE_1', 'REST_TRIM_5', 'REST_TRIM_AND_TRUNCATE'
    setenv('SGE_DATAPATH', '/usr/people/erhee/thesis/mvpa'); % optional
    %% END ENV

# Full Parameters Options Available via setting the environment variables
![](https://writelatex.s3.amazonaws.com/fthqwsxnzkkw/uploads/6707/5458440/1.png)