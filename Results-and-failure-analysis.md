# Results and Failure Analysis

## Official Fold 0

All results below use 4,288 matched recorded starts across eight volume-held-out grids. Exact-stop rates weight volumes equally; acquisition costs and counts pool starts.

| Controller | Cap 25 exact (%) | Mean scans | Cap 50 exact (%) | Mean scans |
| --- | ---: | ---: | ---: | ---: |
| Classical | 17.42 | 18.13 | 26.78 | 20.15 |
| Classical + Reserve | 28.61 | 18.61 | 33.75 | 20.83 |
| Learned | 23.21 | 18.96 | 30.62 | 27.98 |
| Learned + Reserve | 41.19 | 18.80 | 48.80 | 27.87 |
| **LAST** | **55.61** | 24.30 | **70.49** | 48.67 |

![Success versus mean acquisition cost](assets/success-cost.png)

## Comparing Matched Starts

At cap 25, LAST solves 699 additional starts with zero losses relative to the learned early-stop comparator. This is +14.42 percentage points in volume-mean success, at +5.49 mean scans. Seven volumes improve, one ties. A volume-bootstrap interval of +5.72 to +23.74 points describes the eight-volume paired difference, without treating shared-grid starts as independent specimens.

Against Classical, LAST gains 1,932 starts and loses 287, and it is more successful on all eight volumes; the zero-loss result belongs to the matched learned comparison only. At cap 50, LAST spends 20.80 more scans than early stopping. It buys success with acquisitions, and the cost is reported alongside every gain.

![Per-volume effects at cap 25](assets/paired-volumes.png)

## Reaching the Expert Setting and Stopping

![Expert visits and actual stops for both caps](assets/visits-and-stops.png)

At cap 25, every one of the 2,417 LAST episodes obtaining the expert frame stops at it on official fold 0. The remaining 1,871 episodes do not acquire it: 1,769 wrong stops and 102 boundary exits. This restriction is benchmark-specific. In development G3, the full-budget controller reaches the target on 53.32% but stops there on 51.70%, by volume mean.

The agreement of expert labels with the weakest-direction sharpness score (39 of 40 recorded grids) supports the simple reserve here. Limited synthetic Gaussian-noise tests preserved the score maximizer in 37 to 40 grids depending on perturbation strength; they do not cover physical drift or charging.

## Controls and Failed Runs

I kept a [classical fallback](Classical-search) so each learned experiment had a reference. The [evaluation notes](Data-and-evaluation) explain the limits of revisiting fold 0 after earlier variants had been scored on it.

The first DeepFocus fine-tuning schedule ran out of system memory. I moved the inputs to disk-backed arrays and used the same revised schedule for both CNNs before scoring. Neither CNN improved on the learned reference in that test. [Transfer experiment](Image-transfer-experiments)

## Limits and Next Steps

The held-out grids share acquisition dates with training, the fold was inspected across controller variants, and the date-group tests informed selection. Scan counts stand in for dose and time. The next steps are a test on new specimens and a live instrument, intermediate stopping budgets on fresh data, and a probabilistic search competitor.
