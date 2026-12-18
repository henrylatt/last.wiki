# Learning to Search

## Choosing the Next Move

A model that predicts the absolute correction from one image must resolve the ambiguity of focus and stigmation using that specimen's texture. I trained a policy to use changes in sharpness after a move to choose its next move. The upstream action space supplies STOP and twelve movements (one or two lattice steps along one axis).

## Observations and Training

The final policy uses two features from each acquired frame:

- `steer_lmin_s2`: the smaller eigenvalue of the smoothed gradient-energy matrix; a measure of contrast in the weaker gradient direction.
- `polar_total`: total Fourier magnitude in the selected annulus.

Features are log-transformed. The 71-element observation includes the current two standardized features, change from the first frame, observed neighboring settings and their feature differences, five prior acquisitions with relative offsets, the best acquired frame and a count of distinct settings. Empty neighbors have an indicator. Absolute expert coordinates and remaining budget are deliberately excluded from the classifier input.

I used a histogram-based gradient-boosted classifier and [dataset aggregation (DAgger)](https://proceedings.mlr.press/v15/ross11a.html). The training oracle knows the expert center and moves along the axis of largest remaining displacement. Cross-fitted rollouts on development volumes generate corrective action labels for states reached by learned behavior. Initial oracle trajectories and two later aggregation rounds are fitted together. The final fit uses 32 volumes, 6,000 starts per round, 60 boosting iterations, 31 leaves and seed 0.

## Feature Comparisons

I tested augmenting the two features with directional Fourier and structure-tensor measurements. An orientation-scrambled placebo helped distinguish directional information from incidental extra feature dimensions. Neither the directional arm nor the learned recognition models justified promotion over the simpler features and fixed score in the tested setting.

Development used held-out acquisition dates. The learned policy with a reserve beat the classical verified comparator in two groups and lost the third; this was not uniformly superior. I retained a two-channel policy and used the official volume fold as the fixed comparison.

## Results at 25 Scans

At cap 25, the learned search alone achieves 23.21% exact stops. It acquires the expert setting in 1,764 starts but terminates there in 969. The same model with a last-scan reserve achieves 41.19%. Its 1,718 target acquisitions are all successful exact stops on this fold.

The model did not solve every search problem. I next tested whether external data could supply a useful correction, before isolating termination itself.
