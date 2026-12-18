# References

These are the papers, datasets and software that LAST and this Wiki rely on, followed by my thanks.

## Papers

- J. Binding, S. Mikula, and W. Denk. Low-dosage maximum-a-posteriori focusing and stigmation (MAPFoSt). *Microscopy and Microanalysis*, 19(1):38-55, 2013. [doi:10.1017/S1431927612013852](https://doi.org/10.1017/S1431927612013852)
- P. J. Schubert, R. Saxena, and J. Kornfeld. DeepFocus: fast focus and astigmatism correction for electron microscopy. *Nature Communications*, 15:948, 2024. [doi:10.1038/s41467-024-45042-3](https://doi.org/10.1038/s41467-024-45042-3)
- A. J. Pattison, S. M. Ribet, M. M. Noack, G. Varnavides, K. Park, E. J. Kirkland, J. Park, C. Ophus, and P. Ercius. BEACON, automated aberration correction for scanning transmission electron microscopy using Bayesian optimization. *npj Computational Materials*, 11:274, 2025. [doi:10.1038/s41524-025-01766-4](https://doi.org/10.1038/s41524-025-01766-4)
- S. Ross, G. Gordon, and D. Bagnell. A reduction of imitation learning and structured prediction to no-regret online learning (DAgger). In *Proceedings of the Fourteenth International Conference on Artificial Intelligence and Statistics*, PMLR 15:627-635, 2011. [proceedings.mlr.press/v15/ross11a](https://proceedings.mlr.press/v15/ross11a.html)
- B. Berkels, P. Binev, D. A. Blom, W. Dahmen, R. C. Sharpley, and T. Vogt. Optimized imaging using non-rigid registration. *Ultramicroscopy*, 138:46-56, 2014. [doi:10.1016/j.ultramic.2013.11.007](https://doi.org/10.1016/j.ultramic.2013.11.007)
- M. Titze, C. Genoud, and R. W. Friedrich. SBEMimage: versatile acquisition control software for serial block-face electron microscopy. *Frontiers in Neural Circuits*, 12:54, 2018. [doi:10.3389/fncir.2018.00054](https://doi.org/10.3389/fncir.2018.00054)
- K. Zhang, M. Ma, L. Menezes, Y. Liu, Y. Zhu, M. Stanko, Z. Y. Wang, D. Yu, J. Howe, and J. Hattrick-Simpers. SEM-FASTGym: Dataset and Reinforcement Learning Agent for Focus and Astigmatism Correction on Scanning Electron Microscope. Unpublished manuscript, privately shared with the author, 2026. It isn't publicly available, so there's no link.

## Data and Code

- K. Zhang, J. Howe, and J. Hattrick-Simpers. *SEM-FASTGym Dataset v1.0*, version 1.0.0, 2026. Zenodo, CC BY 4.0. [doi:10.5281/zenodo.25042491](https://doi.org/10.5281/zenodo.25042491)
- K. Zhang et al. *SEM-FASTGym* source code, version 1.0.0, MIT license, 2026. [GitHub, revision 95d5048](https://github.com/zzy-kevin/SEM-FASTGym/tree/95d5048c8623050ba747a8a16940952c23c87350)
- P. J. Schubert and J. Kornfeld. *DeepFocus Dataset 1.0*, 2023. Zenodo. [doi:10.5281/zenodo.8416524](https://doi.org/10.5281/zenodo.8416524)
- SBEMimage source code at the revision I read. [GitHub, revision 0eea937](https://github.com/SBEMimage/SBEMimage/tree/0eea9375dfb554aac8912fb6e69fcd9a3c8b1c05)
- LAST source code, MIT license. [github.com/henrylatt/last](https://github.com/henrylatt/last)

## Tools

- AI assistants: [ChatGPT](https://chatgpt.com) and [Codex](https://openai.com/codex) by OpenAI, [Claude](https://claude.ai) by Anthropic, and [OpenCode](https://opencode.ai) Go workers running DeepSeek V4.1 Flash. [Research Workflow and Agents](Research-workflow-and-agents) describes how I used them.
- Literature search: [Valency MCP Bond](https://blog.valency.io/posts/bond-ga/). See [Literature Search with Bond](Literature-search-with-Bond).
- Video: animated with [ManimGL](https://github.com/3b1b/manim). The music is "Trinkets" by Vincent Rubinetti.

## Thank You

A big thank you to Kevin Zhang, Jane Howe, Jason Hattrick-Simpers and the rest of the SEM-FASTGym team at the University of Toronto. LAST only exists because they recorded the dataset and released it, along with the simulator, for anyone to use. Thanks as well to P. J. Schubert, R. Saxena and J. Kornfeld for making the DeepFocus data public, to Valency for Bond, and to Vincent Rubinetti for the music in the video.

And thank you to the organizers of Microscopy Hackathon 3 for setting up challenge 3.25. It was a lot of fun to work on!
