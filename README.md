<h1 align="center">Minerva</h1>

<p align="center">
  <strong>Reinforcement Learning with Verifiable Rewards for Cyber Threat Intelligence LLMs</strong><br>
  Transactions on Machine Learning Research (TMLR) · 2026
</p>

<p align="center">
  <a href="https://maveryn.github.io/minerva-tmlr/"><img alt="Project Page" src="badges/project.svg"></a>
  <a href="docs/assets/pdfs/minerva-camera-ready.pdf"><img alt="Paper" src="badges/paper.svg"></a>
  <a href="https://openreview.net/forum?id=w1IMu9exKC"><img alt="OpenReview" src="badges/openreview.svg"></a>
  <a href="https://github.com/Athena-Software-Group/minerva"><img alt="Code" src="badges/code.svg"></a>
  <a href="https://maveryn.github.io/minerva-tmlr/#results"><img alt="Results" src="badges/results.svg"></a>
</p>

Minerva is a framework for training language models on cyber threat intelligence
(CTI) tasks with verifiable rewards. **Minerva-CTI** contains 32,000 training
examples across 16 tasks, each with a task-specific verifier. **MinervaRL**
supplements GRPO with verified teacher traces for prompts where the model
produces no fully correct answer.

Across four backbones and 12 CTI benchmarks, MinervaRL improves the mean
score by **15.8 percentage points over the base models** and **4.3 points
over GRPO**.

![Minerva training pipeline with task-specific verifiers and teacher traces for hard prompts](docs/assets/figures/minerva-overview.svg)

## Results

| Backbone | Base | GRPO | MinervaRL |
| --- | ---: | ---: | ---: |
| Llama-3.1-8B | 48.6 | 56.0 | **60.2** |
| Llama-3.2-3B | 33.1 | 42.1 | **48.3** |
| Qwen3-8B | 37.6 | 47.0 | **53.4** |
| Qwen3-4B | 27.6 | 47.6 | **48.0** |

Values are the 12-task macro averages from Table 1 under greedy single-sample
decoding. The Llama runs start from Instruct checkpoints and the Qwen3 runs
from Base checkpoints. The
[interactive results](https://maveryn.github.io/minerva-tmlr/#results) compare
gains over GRPO and include STaR-CTI, DART-CTI and LUFFY-CTI. Gains vary by
task and backbone. Paired bootstrap intervals measure uncertainty across
evaluation examples for fixed checkpoints.

[Per-task scores (JSON)](site/results.json) · [Training curves](https://maveryn.github.io/minerva-tmlr/#dynamics)

## Code and project page

The [research repository](https://github.com/Athena-Software-Group/minerva)
contains the training code. This repository hosts the paper and project page.

<details>
<summary>Build and preview the project page</summary>

```sh
python -m pip install -r requirements.txt
python scripts/build_site.py
python -m http.server 8000 --directory docs
```

Open [localhost:8000](http://localhost:8000). GitHub Pages serves `docs/` from
`main`. Rebuild after editing the [page configuration](paperpage.yml),
[manuscript metadata](site/paper.yml), [results](site/results.json),
[figures](scripts/draw_figures.py) or [theme](tools/paperpage/src/paperpage/templates/minerva-research/).
The [paperpage notes](tools/paperpage/UPSTREAM.md) record the generator revision
and local changes.

</details>

## Citation

If you use Minerva in your research, please cite the paper.

```bibtex
@article{alam2026minerva,
  title = {Minerva: Reinforcement Learning with Verifiable Rewards for Cyber Threat Intelligence LLMs},
  author = {Alam, Md Tanvirul and Piplai, Aritran and Cardei, Ionut and Rastogi, Nidhi and Worth, Jr., Peter J},
  journal = {Transactions on Machine Learning Research},
  year = {2026},
  url = {https://openreview.net/forum?id=w1IMu9exKC}
}
```

[Download BibTeX](CITATION.bib) · [Read the paper](https://openreview.net/forum?id=w1IMu9exKC)
