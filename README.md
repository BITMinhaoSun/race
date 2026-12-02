<img align="right" width="120" alt="RACE cheetah mascot" src="https://bitminhaosun.github.io/race/assets/img/brand/race-mascot@1x.webp">

# RACE: Learning Multimodal Search through Referential Abstraction and Compositional Evidence

[Project website](https://bitminhaosun.github.io/race/) · [Paper](https://arxiv.org/abs/2610.28382) · [Interactive example](https://bitminhaosun.github.io/race/#watch) · [BibTeX](https://bitminhaosun.github.io/race/assets/data/race.bib)

> **Code release.** We will release the code publicly in this repository immediately after the paper is accepted.

RACE trains multimodal search agents to **identify targets in images and combine evidence about them**. After a single stage of supervised fine-tuning on 12,309 RACE search trajectories, Qwen3.5-27B improved on 9 of 10 benchmarks under the same tool and search budgets.

![Accuracy changes from the Qwen3.5-27B base agent to RACE-27B. Mean accuracy rose from 53.5% to 56.0%. BrowseComp-VL gained 6.3 percentage points and BrowseComp-V³ gained 5.0. The full data table follows.](assets/benchmark-gains.svg)

<details>
<summary>Accuracy for all ten benchmarks</summary>

| Benchmark | Qwen3.5-27B base | RACE-27B | Change (percentage points) |
| --- | ---: | ---: | ---: |
| MM-BrowseComp | 31.3 | 33.5 | +2.2 |
| MMSearch-Plus | 37.6 | 40.2 | +2.6 |
| BrowseComp-V³ | 31.7 | 36.7 | +5.0 |
| VisBrowse-Bench | 48.5 | 51.5 | +3.0 |
| BrowseComp-VL | 47.9 | 54.2 | +6.3 |
| VDR | 24.4 | 27.4 | +3.0 |
| MMSearch | 79.3 | 78.7 | −0.6 |
| SimpleVQA | 74.5 | 75.5 | +1.0 |
| LiveVQA | 84.5 | 85.0 | +0.5 |
| FVQA | 75.7 | 76.8 | +1.1 |
| **Mean** | **53.5** | **56.0** | **+2.5** |

[Compare with other agents](https://bitminhaosun.github.io/race/#results) · [Download the results (CSV)](https://bitminhaosun.github.io/race/assets/data/results.csv)

</details>

## How RACE works

Suppose a photograph shows two actors and the question asks how many years separate their film debuts. **Referential Abstraction (RA)** makes the agent resolve who each person is from the photograph, using search when several candidates fit. **Compositional Evidence (CE)** makes the answer depend on both actors. The agent needs each debut year to calculate the gap.

<details>
<summary>See the task construction and training pipeline (paper Figure 2)</summary>

[![Figure 2. RACE grounds search targets in images, constructs and checks questions, and collects teacher trajectories for fine-tuning.](https://bitminhaosun.github.io/race/assets/img/fig/fig2-pipeline@2x.webp)](https://bitminhaosun.github.io/race/assets/img/fig/fig2-pipeline@3x.webp)

RACE checks the sources for each required fact and tests whether a search agent can identify a target or answer the question from the text alone. Questions that admit a shortcut are revised or discarded. Qwen3.7-Plus then solves the retained questions using the images and search tools. Trajectories with correct final answers provide the supervision for Qwen3.5-27B.

</details>

## How much does each source of evidence matter?

![Left: mean accuracy on four primary benchmarks rises from 37.3% for the base agent to 39.2% with RA alone and 40.5% with RA and CE. Right: on 499 two-image questions, a separate probe scores 40.9% with both images and 8.2% on average when one is withheld.](assets/analysis.svg)

The ablation measures what each training operation adds. The image-removal experiment tests whether a separate search probe can still solve a two-image task when it sees just one image. [Experimental details and trajectory audit](https://bitminhaosun.github.io/race/#analysis)

<details>
<summary>Cite the paper</summary>

```bibtex
@misc{tao2026race,
  title = {RACE: Learning Multimodal Search through Referential Abstraction and Compositional Evidence},
  author = {Eric Tao and Minhao Sun and Liyan Liu and Zhijing Wu and Xiaohan Yu and Lang Mei and Li Huang and Chao Feng and Jinchao Ma and Sichen Kang and Siyu Mo and Chong Chen},
  year = {2026},
  eprint = {2610.28382},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  doi = {10.48550/arXiv.2610.28382},
  url = {https://arxiv.org/abs/2610.28382}
}
```

</details>
