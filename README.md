# Benchmarks' First Exam (BFE 1.1)

**Benchmarks' First Exam (BFE 1.1)** is the 13-level benchmark scale (L0–L12 across four structural bands) introduced in *Benchmarks' First Exam: 13 Levels of AI Benchmarks* by **Koutian Wu** (UT Austin, Benchmark Radar), **Ergan Shang** (Carnegie Mellon University), **Jiajun Xu** (MedArise, Inc.), and **Xinmei Yang** (Harvard University). Contact: `k@benchmark-radar.org`.

Before a benchmark examines an AI system, it sits an exam of its own: **what answer status and task scope does a passing score require?** BFE 1.1 classifies AI benchmarks by structural scope and epistemic openness—rather than item difficulty—from retrieval (L0) to formulating new research problems (L12), separating known-answer exams and baseline-bounded tasks (L0–L8) from targets for which nobody held an answer key at run start (L9–L12: open problems, live forecasting, prospective taste and judgment, and problem formulation).

## Links

- **Website:** https://benchmarkfirstexam.com (also reachable via https://benchmarksfirstexam.com)
- **arXiv:** https://arxiv.org/abs/2612.02337
- **alphaXiv:** https://www.alphaxiv.org/abs/2612.02337
- **Companion monograph:** [Understanding AI Benchmarks](https://ai-benchmark-book.com/) ([简体中文](https://ai-benchmark-book.com/zh-CN/), [GitHub](https://github.com/ktwu01/ai-benchmark-book))
- **Labels (Hugging Face):** https://huggingface.co/datasets/ktwu01/benchmark-radar/tree/main/bfe-1.0
- **Data source:** [Benchmark Radar](https://benchmark-radar.org) ([code](https://github.com/ktwu01/benchmark-radar), [dataset](https://huggingface.co/datasets/ktwu01/benchmark-radar); census on release [v0.16.0](https://github.com/ktwu01/benchmark-radar/releases/tag/v0.16.0), model cards on [v0.18.0](https://github.com/ktwu01/benchmark-radar/releases/tag/v0.18.0))
- **Interactive model-card chart:** https://benchmark-radar.org/bfe/

## Classify a benchmark

Use the [BFE 1.1 boundary tests and evidence requirements](https://benchmarkfirstexam.com/#rubric) to classify the task by what the grader checks. For example, a standalone programming contest problem stays at L1 or L2 even if the grader runs tests. L3 requires tests on changes to a real or realistic project.

<details>
<summary>Copy the BFE 1.1 task card</summary>

For every level, document the scored outcome, agent-visible target, evaluator knowledge, verifier modality, verifier procedure and level rationale. For L9–L12, also record the run-start cutoff and the novelty check or resolution event.

```text
TASK: <id>
BFE VERSION: 1.1
LEVEL: L0 / L1 / ... / L12 / meta-evaluation / unclassified

SCORED OUTCOME: <what decides pass or fail>
AGENT-VISIBLE TARGET: <what the agent receives>
EVALUATOR KNOWLEDGE: <what was known before the run>
EVALUATION CUTOFF: <run-start timestamp; required for L9 to L12>
NOVELTY CHECK OR RESOLUTION EVENT: <required for L9 to L12>
VERIFIER MODALITY: <exact, executable, simulation, model judge, human expert, or hybrid>
VERIFIER PROCEDURE: <checks, equivalence criteria, and evidence link>
LEVEL RATIONALE: <one sentence>

TAGS
  horizon:     single-turn | multi-turn | cross-session | streaming | lifelong
  state:       stateless | workspace | memory | persistent learning state
  interaction: text | tools | browser | desktop | code | embodied | multi-agent
  evaluation:  exact | executable | simulation | model judge | human expert
  risk:        privacy | security | policy compliance | destructive action
  resources:   latency | cost | compute | memory | network

SLIM ASSESSMENT: <link or pending>
CLASSIFIED BY: <name>
DATE: <date>
```

</details>

## Key Findings (Census v0.16.0 & Model Cards v0.18.0)

| BFE 1.1 Band | All census dedup. (v0.16.0, *n* = 4,525) | Shared 95: census blurbs (*n* = 20) | Shared 95: full sources (*n* = 90) | Model cards: benchmarks (v0.18.0, *n* = 169) | Model cards: mentions (v0.18.0, *n* = 1,613) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Band 1:** Single known answer (L0–L2) | 3,672 (81.1%) | 14 (70.0%) | 59 (65.6%) | 101 (59.8%) | 891 (55.2%) |
| **Band 2:** Work in an environment (L3–L5) | 623 (13.8%) | 5 (25.0%) | 29 (32.2%) | 61 (36.1%) | 696 (43.1%) |
| **Band 3:** Known-outcome research & eval (L6–L8) | 229 (5.1%) | 1 (5.0%) | 2 (2.2%) | 5 (3.0%) | 22 (1.4%) |
| &nbsp;&nbsp;*of which L8 (self-improvement / baseline opt.)* | *106 (2.3%)* | *1 (5.0%)* | *2 (2.2%)* | *4 (2.4%)* | *20 (1.2%)* |
| **Band 4:** Unknown answers (L9–L12) | 1 (0.02%) | 0 (0.0%) | 0 (0.0%) | 2 (1.2%) | 4 (0.2%) |
| **Total levelled** | **4,525 (100.0%)** | **20 (100.0%)** | **90 (100.0%)** | **169 (100.0%)** | **1,613 (100.0%)** |

- **33,735** records screened in Benchmark Radar v0.16.0 (**29,891** discovery artifact records across 41 sources + **3,844** catalog records across 6 leaderboards/registries), yielding **14,109** AI benchmark records and **4,525** exact-identifier deduplicated levelled benchmarks (**4,631** raw before removing 106 overlapping levelled pairs).
- **81.1%** of deduplicated levelled census benchmarks (**3,672 / 4,525**) and **55.2%** of levelled frontier model-card mentions (**891 / 1,613** across **121** model cards from **18** organizations) score a single known answer (L0–L2). Known-answer exams such as Humanity's Last Exam and FrontierMath sit at L2 because they grade a fixed answer key, not because they are easy.
- Benchmarks that labs choose to report—and reading their full sources rather than short catalog blurbs—raise Band 2 (L3–L5) from **13.8%** in the census to **36.1%** of levelled model-card benchmarks, and weighting by card mentions adds **+7.1** percentage points to **43.1%**.
- Only **1 of 4,525** deduplicated levelled census benchmarks (LiveMacroEval, L10 *Live forecasting*) and **2 of 169** levelled model-card benchmarks (**4 of 1,613** mentions, **0.2%**: ForecastBench and Prophet Arena at L10, both from 1 of 18 organizations) test answers nobody held when the run started; **0** reach L9 (*Open problems*), L11 (*Taste & judgment*), or L12 (*Problem formulation*).

## Figures

**Figure 1. Most levelled benchmarks score one answer to a question.** Share of levelled benchmarks at each BFE 1.1 level, for 2,555 new benchmarks found from July to November 2026 and 2,076 catalog benchmarks (4,525 after exact-identifier deduplication). The x-axis breaks between 15% and 48%.

![Figure 1: share of levelled benchmarks at each BFE 1.1 level](figures/levels.png)

**Figure 2. What model cards report, placed on BFE 1.1.** Each point is one of 169 levelled benchmarks that appear in two or more of 121 model cards from 18 organizations, by BFE 1.1 level (x-axis) and number of cards (y-axis, log scale). 101 of 169 (59.8%) and 55.2% of levelled mentions fall at L0 to L2; 2 reach L10, each in 2 cards; none reaches L9, L11, or L12.

![Figure 2: benchmarks reported in model cards, by BFE 1.1 level and number of cards](figures/quadrant.png)

Vector versions: [levels.pdf](figures/levels.pdf), [quadrant.pdf](figures/quadrant.pdf).

## Citation

```bibtex
@misc{wu2026bfe,
  title         = {Benchmarks' First Exam: 13 Levels of AI Benchmarks},
  author        = {Wu, Koutian and Shang, Ergan and Xu, Jiajun and Yang, Xinmei},
  year          = {2026},
  eprint        = {2612.02337},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  doi           = {10.48550/arXiv.2612.02337},
  url           = {https://benchmarkfirstexam.com}
}
```
