# The Microscopy Problem

## Focus and Stigmation

A scanning electron microscope forms an image as a focused electron beam scans a specimen. Defocus broadens the beam. Astigmatism makes its focus differ with direction, producing directional blur. The operator adjusts focus and two stigmator controls to bring the image into acceptable focus.

The three controls interact. A single image may appear sharper after changing a setting without establishing whether another adjustment would improve it further. Image texture also varies with specimen and magnification. An automatic controller must decide which measurements are useful and when it has enough evidence to stop.

In a high-throughput or autonomous laboratory, this matters because each additional test acquisition consumes time and exposes the specimen to the beam. Reducing operator intervention is useful only if the chosen settings and acquisition costs are acceptable.

## Search, Recognition, and Termination

I treated search, recognition, and termination as three separate questions.

- **Search:** can the controller find the expert setting by choosing informative moves?
- **Recognition:** if it has acquired a good image, can it identify the corresponding setting?
- **Termination:** does it return to that setting and stop within the budget?

A controller that finds the expert image but stops elsewhere has a different failure from one that never finds it. I kept that distinction throughout the experiments.

## Related Methods

[MAPFoSt](https://doi.org/10.1017/S1431927612013852) estimates aberrations from deliberately perturbed image pairs. [DeepFocus](https://doi.org/10.1038/s41467-024-45042-3) learns focus and stigmation corrections from images. [BEACON](https://doi.org/10.1038/s41524-025-01766-4) uses Bayesian optimization in scanning transmission electron microscopy. These are useful approaches to study, but instrument type, observation model, calibration and success criterion differ from this project. I used these studies to choose methods to test and evaluated those methods against the SEM-FASTGym benchmark.

See [data and evaluation](Data-and-evaluation) for the exact task I measured.
