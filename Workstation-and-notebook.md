# Digital Twin and Notebook

The [Digital Twin](https://henrylatt.com/projects/last/twin/) uses recorded SEM images from `vol_20` and simulator-rendered images from the two-step margin. It runs five controller policies in the browser.

## Operating Modes

- **Manual** lets you choose focus and the two stigmator settings. Each press of **Scan** costs one scan, including a repeat at the same setting. **Stop** is free.
- **Auto** runs one controller from any of the 729 recorded starting settings at a cap of 25 or 50 scans.
- **Compare** advances two runs by paid scans. When one finishes first, its final frame stays in place. For the example used throughout the write-up, use start 231, cap 25, and compare Learned + Reserve with LAST.

The readout shows the requested and acquired settings, sharpness scores, the reserve candidate, and the path through the three axes. The event log includes free operations such as cached score reads.

## Checking the Browser Against the Reference

The [browser source](https://github.com/henrylatt/last/tree/a28160b4ff3a438a5fb5e73c58d7adc08a33665d/presentation/workstation) ports the scan rules, classical search, and frozen learned policy to JavaScript. The parity check matched the ordered events, frame identifiers, scan charges, and outcomes of all 7,290 saved episodes for the five controllers at both caps on this volume.

The [earlier replay](https://github.com/henrylatt/last/tree/a28160b4ff3a438a5fb5e73c58d7adc08a33665d/presentation/twin) plays three saved examples from the submission period. The full Digital Twin is the later browser implementation.

## Colab

The [Colab notebook](https://colab.research.google.com/github/henrylatt/last/blob/main/notebooks/LAST.ipynb) follows the same pair of runs at start 231, then recomputes the paired comparison from the saved episodes. It uses a CPU runtime and the packaged evidence. The [reproduction notes](Reproduction) cover simulator replay.
