# Data and Evaluation

## Recorded Images

[SEM-FASTGym v1.0](https://doi.org/10.5281/zenodo.25042491) includes 40 volumes of 388 × 388 pixel images acquired at combinations of focus, stigmator X and stigmator Y. Each volume is an integer lattice centered on the expert setting. Step sizes vary between volumes. The simulator can synthesize a two-step margin beyond the recorded range; images inside the original grid are recorded images, not generated microscopy.

I pinned the upstream [source revision](https://github.com/zzy-kevin/SEM-FASTGym/tree/95d5048c8623050ba747a8a16940952c23c87350). The policy sees acquired images, their measured features and relative commanded displacements. It is not given the hidden expert-centered coordinates, volume identifier or unacquired frames.

## Scan Accounting

A reset charges one scan. A requested acquisition, including a return to a different previously acquired setting, charges one scan. A cached score can be read without moving the current setting. A move beyond the margin charges a scan without returning a frame and ends the episode. An explicit STOP itself is free.

Success means an explicit STOP at the expert center within the cap. Passing through the expert center is not enough. The episode log also records whether it was ever acquired, the final acquired setting, requested settings, terminal reason and all scan charges.

## Splits and Matching

Official fold 0 contains 32 training and eight validation volumes; it has 4,288 recorded starts. All primary arms use the same starts, simulator and caps of 25 or 50 scans. Exact-stop percentages average the eight volume-level rates equally. Counts and mean scans pool all starts.

The official fold holds out volumes but not acquisition dates. To test candidate changes during development, I grouped the 32 training volumes by acquisition date into groups G1, G2 and G3 (7, 11 and 14 volumes) and fit on two groups while evaluating the third. These groups informed selection and are not an independent final test. I retained the official fold across variants, so later freezes are not fresh independent confirmation.

## Matching the Same Starts

A high average success rate can hide regressions on individual starting conditions. Matching each arm by volume, cap and start allows paired gains, losses, scan cost and exact failure modes to be examined. The repository accordingly ships compact records for nine arms (77,184 rows), plus 13,122 complete reference trajectories on vol_20. See [reproduction](Reproduction) for how these records are checked.
