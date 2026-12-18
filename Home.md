# LAST Development Log

LAST (Learned Autofocus and Stigmation Tuning) adjusts focus and two stigmators in a scanning electron microscope simulator. I built it for Microscopy Hackathon 3, challenge 3.25, while studying computer science at the University of Connecticut.

## What I Tried

One problem kept showing up in the early runs. A controller would reach the expert setting and stop somewhere else. The [classical baseline](Classical-search) shows how I first measured that failure. I then [trained a policy to choose the next move](Learning-to-search) and tested whether [a correction predicted from image pairs](Image-transfer-experiments) could help. The image-pair model stayed out of the final controller.

## The Stopping Rule

With the trained policy fixed, I [changed when it was allowed to stop](The-stopping-rule). At a 25-scan cap, LAST reached 55.61% exact stops versus 41.19% for Learned + Reserve across eight held-out volumes, at 5.49 additional scans per start. Those results come from 4,288 matched starts in [SEM-FASTGym](Data-and-evaluation). The [failure analysis](Results-and-failure-analysis) breaks out wrong stops, missed settings, and boundary exits.

![Recorded SEM micrographs and the two stopping points at start 231](assets/matched-case.png)

At start 231, Learned + Reserve stops at scan 5. LAST reaches the expert setting and stops at scan 24. Images from [SEM-FASTGym v1.0](https://doi.org/10.5281/zenodo.25042491), CC BY 4.0.

## Where Bond Helped

I used Valency MCP Bond to find work on estimating focus and stigmation from paired images. Reading MAPFoSt led me to test whether aligning the image pairs improved the estimates on the development volumes. It did not improve overall error. [Literature search](Literature-search-with-Bond) and [registration pilot](Image-registration-pilot)

## How I Used Agents

ChatGPT, Codex, Claude and a set of OpenCode Go worker agents did most of the hands-on research, coding and checking, and I made the decisions. Workers only saw public sources and sanitized results, and nothing they suggested counted until it was checked. [Who did what, and what went wrong](Research-workflow-and-agents)

## Project Materials

Try start 231 in the [Digital Twin](https://henrylatt.com/projects/last/twin/), or follow the same comparison in [Colab](https://colab.research.google.com/github/henrylatt/last/blob/main/notebooks/LAST.ipynb). The Twin uses recorded and simulator-rendered frames from one SEM-FASTGym volume.

The [video](https://drive.google.com/file/d/1UFBDfG2O_1BD1HSa-jAKj0SMd0ytODR0/view), [two-page summary](https://docs.google.com/document/d/1Lz3_f7OVzX_WuwjgnM3vA-9GFytlX0vLOsmTUqbwChE/edit) and [paper](https://github.com/henrylatt/last/blob/main/paper/LAST-paper.pdf) cover the entry. The [code](https://github.com/henrylatt/last) and [reproduction notes](Reproduction) explain how to check the saved results.
