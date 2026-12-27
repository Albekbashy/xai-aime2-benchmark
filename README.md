# Reproducing and Benchmarking AIME²: Explainability for Credit Risk on German Credit

XAI Course Project — Prof. Anuradha Kar  
**Team:** Melek, Alex, Abdullah, Aarzoo  
**Presentation:** January 8, 2027

## Overview

This repository reproduces the key claims of **AIME² (2026)** (*Toward a Unified Algebraic Theory of Explainability via Approximate Inverse Operators*, `doi.org/10.1038/s44488-026-00004-0`) from its official repository (`github.com/ntakafumi/aime2`, commit `ad7c96ee32e29d6397cd50046502f994b55ad8f7`), and benchmarks it against **SHAP**, **LIME**, **Permutation Importance**, and **PDP/ICE** on the **German Credit** dataset (OpenML ID 31) across three models: HistGradientBoosting, MLP, and Random Forest.

### Headline Findings
- **Part 1 (Reproduction):** Saved synthetic outputs match the paper after rounding, but real-data agreement scores on WDBC were not reproduced (`AIME²-LIME` cosine similarity `0.404 ± 0.033` vs. reported `0.895`). The released real-data notebook implements a local weighted ridge surrogate rather than Equation 12 and labels `TreeExplainer` output as `KernelSHAP`.
- **Part 2 (Benchmark):** On German Credit, AIME² variants were faster than LIME (and >30× faster than KernelSHAP on MLP), but slower than TreeSHAP on gradient boosting. No AIME² variant matched SHAP or LIME on faithfulness or SHAP on stability, and the released local function (`AIME²-ridge`) gave seed-dependent attributions (`seed cosine ≈ 0`). The MLP-only Jacobian variant performed best among AIME² variants.

## Repository Structure

```text
xai-aime2-repro-german-credit/
├── README.md
├── requirements.txt
├── LICENSE
├── part1_reproduction/
│   ├── notebooks/       # Final reproduction notebooks (synthetic & WDBC)
│   ├── archive/         # Earlier drafts and exploratory notebooks
│   └── results/         # Saved tables, metrics, and figures
└── part2_benchmark/
    ├── notebooks/       # Final German Credit benchmark notebook(s)
    ├── archive/         # Earlier drafts and failed runs
    └── results/         # Saved tables, metrics, and figures
```

## Setup & Installation

Clone the repository and install the dependencies:

```bash
git clone [https://github.com/Albekbashy/xai-aime2-repro-german-credit.git](https://github.com/Albekbashy/xai-aime2-repro-german-credit.git)
cd xai-aime2-repro-german-credit
pip install -r requirements.txt
```

### Environment Used
- **Part 1 (Reproduction):** Python 3.13.2, NumPy 2.2.0, SciPy 1.16.2, Matplotlib 3.10.6, `[scikit-learn / SHAP / LIME / Pandas versions]` (Apple M2, 8 GB)
- **Part 2 (Benchmark):** Python 3.12.10, NumPy 2.5.5, pandas 3.1.2, scikit-learn 1.10.0, SHAP 0.54.1, LIME 0.2.0.1 (Windows 11, AMD64, 8 logical CPUs; total runtime ~32.4 min)

## How to Run

### Part 1: Reproduction (`part1_reproduction/`)
Open and run the final notebooks in `part1_reproduction/notebooks/` in order:
1. `synthetic_repro.ipynb` — Synthetic fidelity, stability, and equivariance checks.
2. `wdbc_repro.ipynb` — Wisconsin Diagnostic Breast Cancer (WDBC) comparison across seeds `[42, 0, 1, 2, 3]`.

### Part 2: Benchmark (`part2_benchmark/`)
Open and run the final notebook in `part2_benchmark/notebooks/`:
1. `german_credit_benchmark.ipynb` — Trains HistGradientBoosting, MLP, and Random Forest on German Credit (seeds `42, 1337, 2026`), runs AIME² variants (`ridge`, `operator`, `Jacobian`, `global`) alongside SHAP, LIME, Permutation Importance, and PDP/ICE, and computes all evaluation metrics.

*Note: Earlier iterations and exploratory runs are kept in each part's `archive/` folder for transparency.*

## Contributors
- **Melek:** `[code & writing contributions]`
- **Alex:** `[code & writing contributions]`
- **Abdullah:** `[code & writing contributions]`
- **Aarzoo:** `[code & writing contributions]`

## References & License
- **Original AIME² repository:** https://github.com/ntakafumi/aime2 (pinned commit `ad7c96ee32e29d6397cd50046502f994b55ad8f7`)
- **Datasets:** [WDBC (UCI)](https://doi.org/10.24432/C5DW2B), [German Credit (OpenML 31)](https://openml.org/d/31)
- **License:** MIT License (see `LICENSE`). This work is a research evaluation only and is not credit advice or an adverse-action system.
````[cite: 1, 2, 3, 4, 5, 7, 10, 12, 21, 22, 24, 27]
