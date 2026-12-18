# Image Registration Pilot

## Why I Tested Registration

MAPFoSt estimates focus and stigmation from a pair of deliberately perturbed frames taken at a known focus offset. Reading the method and its [implementation in SBEMimage](https://github.com/SBEMimage/SBEMimage/tree/0eea9375dfb554aac8912fb6e69fcd9a3c8b1c05) gave me specific things to check about calibration, windowing, and alignment. The two frames are separate acquisitions, and the specimen can shift between them, so I asked whether registering the frames before fitting would improve the estimate. [Berkels et al.](https://doi.org/10.1016/j.ultramic.2013.11.007) on scan registration came up in the same search. I found these papers with Bond, as described in [Literature Search with Bond](Literature-search-with-Bond).

## Setup

I ran the pilot on the SEM-FASTGym development volumes only, never the official fold. The test set was 16 image pairs from development volumes acquired on two held-out dates. I compared three versions of the MAPFoSt-style fit: registered pairs, unregistered pairs, and a sham registration as a control. I also tried a ridge regressor on ordered frame pairs against one using a single frame.

## Results

| Estimate | Mean absolute error (lattice steps) |
| --- | ---: |
| MAPFoSt-style fit, registered | 1.80 |
| MAPFoSt-style fit, unregistered | 1.67 |
| MAPFoSt-style fit, sham registration | 1.81 |

Registration didn't lower the overall error. The ordered-pair ridge regressor lowered the focus error compared with a single frame (1.31 versus 1.69 steps), but it didn't help with the stigmators. I set both approaches aside, and neither one went into closed-loop control. The [Image Transfer Experiments](Image-transfer-experiments) page covers the other image-pair test, which used DeepFocus pretraining.
