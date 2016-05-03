# Getting Started
The best place to start is mvpa/reval_noreval_noise_nonoise_classifier_Rplot.m. This is a top-level code that loops through different parameter combinations (See parameters) for MVPA, runs MVPA if it hasn't been run yet, loads the MVPA results, and plots them. Each different parameter combination may invoke different matlab subroutines, and those subroutines are named appropriately, such as mvpa_Loc1XRest_Face_Scene.m for MVPA that trains on Localizer 1 and Tests of Rest data using Face and Scene masks.

# Parameters
1. Classifiers - see load_classifiers.m
2. Aggregation Methods - see load_aggregation_methods.m