# The Stopping Rule

## Why I Changed the Stopping Rule

The learned policy often finished with remaining scans but at the wrong setting. In development group G1, 2,124 of 4,763 early-stop runs terminated incorrectly before the reserve; their median stopping time was 11 scans. This suggested a simpler intervention than fitting another image model: continue the search and reserve enough budget to return to the best observed image.

The sharpness analysis also gave a concrete reason to retain a deterministic score. Across the 40 recorded lattices, the expert center is the unique maximum of `steer_lmin_s2` in 39 volumes. That agreement only holds for the benchmark labels. It doesn't show how LAST would do on a real microscope, and it says nothing about how those labels were chosen.

## How LAST Uses the Scan Budget

Let B be the acquisition cap and t the count of scans already charged. At t < B − 1, LAST masks the learned STOP class and selects the most probable movement. At t = B − 1, it selects the acquired setting with the maximum first-channel score.

- If already at the selected setting, issue STOP.
- Otherwise request a paid acquisition at the selected setting, then STOP.
- If a move exits the simulator's valid range, the episode ends according to the simulator rules.

Score ties preserve the first acquisition's order. The reserve may jump along multiple axes even though ordinary learned moves change one axis. No parameters are retrained for the full-budget variant.

## Isolating the Stopping Decision

Learned + Reserve uses the identical classifier but accepts its STOP; the reserve intervenes only if the model still wants to move at the final decision. LAST always applies the reserve at that decision, ignoring earlier STOP predictions.

For the three development date groups, suppressing premature STOP changed exact-stop rates from 33.90% to 46.67%, 23.05% to 30.55%, and 49.20% to 51.70%. The mean across groups increased from 35.38% to 42.97%. Pooled mean scans rose from 20.92 to 24.32; boundary exits increased from 463 to 464. The full-budget rule was selected before its own frozen official-fold evaluation, although earlier variants had already scored on that fold.

## Start 231

![Micrographs and stopping behavior at one matched start](assets/matched-case.png)

On vol_20 at start (−2, 3, 1), Learned + Reserve stops incorrectly after five scans. LAST first acquires the expert image at scan 17 and continues to the reserve. It is already at the best setting at scan 24, so no return scan is charged. The two controllers therefore stop at different settings with the same starting condition and classifier.

The replay page in `presentation/twin/` also contains a shared failure with a paid reserve return and a case in which the classical search succeeds but the learned controllers miss. I picked these episodes to show the behavior, so they don't say how often it happens.
