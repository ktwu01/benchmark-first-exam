# Benchmarks' First Exam (BFE 1.0)

**Benchmarks' First Exam (BFE 1.0)** is the 13-level taxonomy (L0–L12) introduced in *Benchmarks' First Exam: 13 Levels of AI Benchmarks* by **Koutian Wu** (UT Austin) and **Ergan Shang** (Carnegie Mellon University). Contact: `k@benchmark-radar.org`.

Before a benchmark examines an AI system, it sits an exam of its own: **which ability does a passing score require?** BFE 1.0 orders AI benchmarks across all domains from retrieval (L0) to predicting any state of the world (L12), separating harder known-answer exams (L0–L8) from benchmarks that score answers nobody held when the run started (L9–L12).

## Links

- **Website:** https://benchmarkfirstexam.com (also reachable via https://benchmarksfirstexam.com)
- **arXiv:** https://arxiv.org/abs/2612.02337
- **Paper PDF:** https://benchmarkfirstexam.com/assets/paper.pdf
- **alphaXiv:** https://www.alphaxiv.org/abs/2611.ai-benchmarks-difficulty-levels
- **Labels (Hugging Face):** https://huggingface.co/datasets/ktwu01/benchmark-radar/tree/main/bfe-1.0
- **Data source:** [Benchmark Radar](https://benchmark-radar.org) ([code](https://github.com/ktwu01/benchmark-radar), [dataset](https://huggingface.co/datasets/ktwu01/benchmark-radar); census on release [v0.16.0](https://github.com/ktwu01/benchmark-radar/releases/tag/v0.16.0), model cards on [v0.18.0](https://github.com/ktwu01/benchmark-radar/releases/tag/v0.18.0))
- **Interactive model-card chart:** https://benchmark-radar.org/bfe/

## Key Findings (Jul–Nov 2026 Census)

- **33,735** records labelled (**29,891** discovery records across 41 sources + **3,844** catalog benchmarks across 6 leaderboards/registries).
- **74.0%** of levelled new benchmarks (and **90.4%** of catalog benchmarks; **81.1%** of **4,525** exact-identifier deduplicated levelled records) score a single known answer (L0–L2), a share that did not fall from August to November 2026.
- Only **1 of 4,631** levelled benchmark records (**1 of 4,525** deduplicated) reaches L9 or above (an L10 live macro nowcast benchmark).
- Blind second-labeller check (n = 1,500): **κ = 0.78** on benchmark identification; reproduces the level distribution.

## Figures

**Figure 1. Most levelled benchmarks score one answer to a question.** Share of levelled benchmarks at each BFE 1.0 level, for 2,555 new benchmarks found from July to November 2026 and 2,076 catalog benchmarks. The x-axis breaks between 15% and 48%.

![Figure 1: share of levelled benchmarks at each BFE 1.0 level](figures/levels.png)

**Figure 2. What model cards report, placed on BFE 1.0.** Each point is one of 169 levelled benchmarks that appear in two or more of 121 model cards from 18 organizations, by level (x-axis) and number of cards (y-axis, log scale). 101 of 169 (59.8%) fall at L0 to L2; 2 reach L10, each in 2 cards.

![Figure 2: benchmarks reported in model cards, by BFE 1.0 level and number of cards](figures/quadrant.png)

Vector versions: [levels.pdf](figures/levels.pdf), [quadrant.pdf](figures/quadrant.pdf).

## Citation

```bibtex
@misc{wu2026bfe,
  title         = {Benchmarks' First Exam: 13 Levels of AI Benchmarks},
  author        = {Wu, Koutian and Shang, Ergan},
  year          = {2026},
  eprint        = {2612.02337},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  doi           = {10.48550/arXiv.2612.02337},
  url           = {https://benchmarkfirstexam.com}
}
```
