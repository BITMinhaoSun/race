# RACE: Learning Multimodal Search through Referential Abstraction and Compositional Evidence

[Project website](https://bitminhaosun.github.io/race/) · [Paper (arXiv)](https://arxiv.org/abs/2610.28382) · [Interactive example](https://bitminhaosun.github.io/race/#watch) · [BibTeX](https://bitminhaosun.github.io/race/assets/data/race.bib)

> **Code release.** We will release the code publicly in this repository immediately after the paper is accepted.

## How RACE works

<img align="right" width="160" alt="RACE cheetah mascot" src="https://bitminhaosun.github.io/race/assets/img/brand/race-mascot@1x.webp">

RACE generates training questions for multimodal search agents. Consider a question about the gap between two actors’ film debuts. To answer it, an agent must identify both actors in a photograph, look up each debut year, and calculate the difference. RACE builds these dependencies into its questions through two operations.

- **Referential Abstraction (RA)** replaces clues that give away a target’s identity with references grounded in the image. When several people fit a description, the agent searches for evidence to determine which person it refers to.
- **Compositional Evidence (CE)** combines facts about multiple targets from one or more images. Each target contributes a fact the agent needs to determine the answer.

## Results

After one stage of supervised fine-tuning on **12,309 RACE search trajectories**, Qwen3.5-27B improved on **9 of 10 benchmarks**. The base and fine-tuned agents used the same tools and search budgets.

| Accuracy (%) | Qwen3.5-27B base agent | RACE-27B | Gain (percentage points) |
| --- | ---: | ---: | ---: |
| **Mean across all 10 benchmarks** | **53.5** | **56.0** | **+2.5** |
| BrowseComp-VL | 47.9 | 54.2 | +6.3 |
| BrowseComp-V³ | 31.7 | 36.7 | +5.0 |

[Full benchmark results](https://bitminhaosun.github.io/race/#results) · [Ablations and analysis](https://bitminhaosun.github.io/race/#analysis)
