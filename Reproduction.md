# Reproduction

## Inspecting the Saved Records

The repository README owns installation commands, exact dependency versions, source revisions and file hashes. Use its pinned release when reproducing a result. With the documented environment installed, these commands check saved evidence without downloading the microscopy dataset or deserializing the model:

```sh
python -m last verify
python -m last stats --check
```

Verification checks 77,184 compact records (nine arms at two caps), the complete 13,122 reference traces for vol_20 and the recorded file fingerprints. Statistics are regenerated from the evidence. Missing or corrupted records fail the check; an offline check is not a new simulated acquisition.

## Frozen Simulator Replay

The official dataset archive and exact pinned upstream source are separate inputs. The repo uses the Python 3.14 replay lock and frozen classifier. The README's preparation, replay and compare commands configure an isolated environment and write new records for comparison with reference evidence. They compare outcomes, requested and acquired settings, events, charges and frame hashes where available.

The engineering review reran five primary arms across eight volumes, two caps and 4,288 starts (42,880 episodes). All matched the frozen evidence, including the decompressed output. The later presentation release's local checks passed in both documented environments (30 tests each); no new simulator rerun was required for presentation-only changes. Hosted CI and live-instrument behavior are not established by these tests.

## Checking the Digital Twin

After the model was chosen, the browser parity check matched all 7,290 saved episodes used to check the Digital Twin on `vol_20`. The [Digital Twin and Notebook](Workstation-and-notebook) page describes that check.

## Regenerating Figures and Optional Analyses

From the checkout with the replay environment installed:

```sh
python -m last.figures new-figures
python presentation/case_figure.py presentation/assets new-figures
```

The plots use the saved episode records, development reports and verified reference-frame assets; sources and underlying values are recorded in the figure manifest. The default paths avoid new training. The optional development and transfer commands are in the README.

## Attribution

Original LAST code uses MIT; upstream code retains its MIT notice. SEM-FASTGym images and derived replay assets are attributed to the versioned [CC BY 4.0 dataset](https://doi.org/10.5281/zenodo.25042491). DeepFocus data and its paper are credited separately. The project does not redistribute the external datasets or confidential source material.
