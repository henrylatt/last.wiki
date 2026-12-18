# Image Transfer Experiments

## Hypothesis

The 32 training volumes are a limited basis for learning how unfamiliar textures respond to focus and stigmation. A pretrained image encoder might help estimate corrections from observations already acquired by the policy. An unseen specimen on the original instrument, however, is a different generalization problem from transferring weights between instruments.

I considered [DeepFocus](https://doi.org/10.1038/s41467-024-45042-3) as a source of external aberration-labeled images. Its published results motivate the hypothesis but do not establish transfer to the Hitachi benchmark.

## Comparing Two CNNs

I prepared 4,400 frames from 400 series in parts 0 and 1 of the [DeepFocus dataset](https://doi.org/10.5281/zenodo.8416524). Two CNN regressors of identical architecture were fine-tuned on SEM-FASTGym, either initialized from scratch or from that pretraining run. Each could replace the third acquisition's move with one predicted three-axis correction based on the first two frames. Both observations were already paid for. The learned search and early-stop reserve remained unchanged.

## Training on the Local GPU

GPU qualification on the local RX 7600 ran a representative pair-training benchmark with working forward/backward passes, parameter updates and GPU tensor placement. The measured throughput was about 688 pairs/s versus 82 on CPU for that workload. This did not establish an 8.4× speedup for any other model or the full workflow.

In the initial fine-tune, concurrent frame copies exhausted memory. I switched to disk-backed arrays and a matched 6,000-step schedule per arm before scoring; the amended schedule is part of the experiment's limits.

## Development Results

![Development group results and CNN jump comparison](assets/development.png)

| Controller | Group-mean exact stop |
| --- | ---: |
| Learned + Reserve | 35.38% |
| Scratch CNN jump | 34.20% |
| DeepFocus-initialized CNN jump | 34.24% |

The transfer variant missed the predeclared two-point expert-reaching advantage over scratch in every group. Both CNN jumps increased boundary exits overall and failed to improve the reference's group-mean exact-stop rate. Neither was promoted to the official fold.

This is a negative result for one architecture, one seed, limited pretraining and one injected correction; it is not evidence that DeepFocus or transfer learning in general is ineffective. Raw data and network checkpoints are not redistributed in the repository. The optional experiment retains saved predictions and evaluation code.
