# Research Workflow and Agents

AI agents did most of the hands-on work in LAST, so I want to be clear about who did what. I was the sole student author. I set the priorities, approved each experiment, picked the headline result, and I'm responsible for the claims and the release. The agents did the research, coding and checking around those decisions, and nothing a worker suggested was run without being checked first.

## Who Did What

- ChatGPT helped me plan the research, review results, and draft the writing. Near the end, it also helped me prepare the release materials.
- Codex ran the first research pass. It built the classical search, the evaluation protocol and the first release, and it handed independent assignments to the worker agents.
- Claude ran the research reset that produced the learned search policy and the stopping rule. It wrote down the plan and the tests before seeing any learned result, and added each later test the same way. It also worked on the Digital Twin, the video and the paper.
- OpenCode Go workers running DeepSeek V4.1 Flash gave independent proposals, critiques and checks.
- Valency MCP Bond helped with the literature search, as described in [Literature Search with Bond](Literature-search-with-Bond).

## Rules for the Worker Agents

Each worker started in a fresh session with an empty folder. It got a short brief, public links, and only the sanitized code or aggregate results it needed. No worker ever got the dataset, the microscope frames, credentials or unpublished material, and none of them could publish anything, spend money, or touch the held-out data. At most two ran at a time.

Worker suggestions never ran automatically. A finding only counted once it had been checked against the source code or the saved episodes, and I kept a record of what each worker proposed, where it disagreed, and whether it changed a decision.

## What the Workers Changed

- A critique worker predicted that directional image features wouldn't help, and proposed scrambling their orientation as a placebo control. I added that control before any learned result existed. The prediction held in two of the three date groups and on the final selection.
- A learning worker agreed that the probe image has to be charged a scan and compared against matched observations.
- A verification worker independently recomputed the paired comparisons for the first release.
- The implementation worker wrote a synthetic test for paid returns. Its assumption about stopping after the budget runs out was wrong, so that was fixed before the test was used.
- A twin worker proposed learning drift dynamics for the simulator. The recorded images can't support that, so the Digital Twin only uses the provided simulator.
- A second-opinion worker suggested an uncertainty-guided search (GP-UCB) and a learned STOP network. I wrote both down as future ideas and didn't adopt either one.

## What Went Wrong

A later verification worker stalled and never returned anything. Instead of waiting on it, I had the headline counts recomputed from the saved episodes with a separate audit script, which found no integrity problems. Early on, the Windows command for starting workers dropped multi-line goals, so some of the first memos just repeated the protocol back. Restarting those workers with a one-line brief fixed it.

The agents also made confident mistakes. One draft called DeepFocus "DeepScore" until a review caught it, and that's why every citation and number in the release was checked again against its source.

All of this ran on subscriptions I already had. I didn't pay anything extra for compute or API usage.
