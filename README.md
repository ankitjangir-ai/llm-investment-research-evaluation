# LLM-based scoring of annual reports of 50 Indian large-cap companies, and a backtest of the picks

Does a score built by an LLM from annual reports pick stocks that beat Nifty 50 and Nifty 500? This repository holds the code, inputs, frozen universe and results of one such test.

> **Not investment advice.** This is a research and engineering project. Nothing here is a recommendation to buy or sell any security.

Author: Ankit Jangir

## What it does

1. **Universe:** the 5 largest non-financial companies in each of 10 sectors by AMFI average market cap (Jan to Jun 2025) = 50 companies. 395 annual reports, FY2018 to FY2025.
2. **Stage A, scoring (locked):** Llama 3.1 8B reads each report, answers 22 fixed questions and scores the Management Discussion tone. Numbers come from the statements. 29 items (22 questions and 7 charts), 24 effective because prices are off in Stage A. Final score = 0.5 x CORE + 0.5 x TEXT.
3. **Stage B, ablation:** removes each item and shows what happens to the top-5 return and the rank signal.
4. **Stage C, live check:** Tavily (dated before entry) and Gemini score the Stage A top 5 to pick a top 3.
5. **Stage D, returns:** equal weight, buy and hold, against Nifty 50 and Nifty 500, with baselines and robustness checks.

Cohorts: 2025 (entry 1 Oct 2025, 1 year) and 2023 (entry 3 Oct 2023, 3 years). Exit for both: 1 Oct 2026.

## Headline result

Top 5 portfolio against the indexes (equal weight, buy and hold):

| Window | Top 5 | Nifty 50 | Nifty 500 |
|---|---:|---:|---:|
| Cohort 2025, 1 year | +11.6% | -9.7% | -4.7% |
| Cohort 2023, 3 years | +60.8% | +14.8% | +26.7% |

- **1 year:** both indexes fell while the top 5 rose, about 21 percentage points ahead of the Nifty 50 and 16 ahead of the Nifty 500. (As ratios of ending values this is 1.24x and 1.17x.)
- **3 years:** the top 5 returned 4.1x the Nifty 50's return and 2.3x the Nifty 500's.

All portfolios, equal weight, buy and hold (1 year = cohort 2025, 3 years = cohort 2023):

| Portfolio | 1 year, end | 3 years, end | 1 year, peak | 3 years, peak |
|---|---:|---:|---:|---:|
| Top 3 | -3.8% | +29.1% | +21.6% | +69.6% |
| Top 5 | +11.6% | +60.8% | +32.0% | +107.5% |
| Top 10 | -1.8% | +66.0% | +23.4% | +108.3% |
| Best company of each sector | -7.2% | +68.5% | +20.4% | +136.1% |
| Nifty 50 | -9.7% | +14.8% | +6.0% | +34.8% |
| Nifty 500 | -4.7% | +26.7% | +5.1% | +42.0% |
| *Baseline: lowest 5 by score* | +10.8% | +73.7% | +34.3% | +121.1% |
| *Baseline: all 50 companies, equal weight* | -3.0% | +55.5% | +24.0% | +115.3% |

*End* is the return at the exit date (1 October 2026). *Peak* is the highest close inside the window against the entry close, averaged across the picks. It is a best-case ceiling that cannot be earned, because every stock would have to be sold at its own high. Per-company end and peak returns are in `results/stageD_backtest/backtest_notebook/results/D_holdings.csv`.

**This is not evidence that the score picks winners.** The lowest-scored 5 did about as well, the rank correlation between score and later return is negative (-0.16 to -0.23, intervals include 0), and the 2023 result leans heavily on one stock (BEL). The live-news check added nothing reliable. Two cohorts and 50 companies are a small sample. Full results, baselines, robustness and all limitations are in [`REPORT/LLMFA_Project_Report.md`](REPORT/LLMFA_Project_Report.md).

## Repository layout

```
REPORT/        full project report (method, results, limitations)
docs/          plan, data window, universe notes, scoring item table
inputs/        AMFI list, Nifty 500 sector tags, question files, direction table,
               scoring item table, final universe
reports/       report_manifest.csv (the annual-report PDFs are NOT in this repo)
notebooks/     01_universe           builds the 50-company universe
               02_stageA_scoring     Stage A (GPU)
               03_stageB_ablation    return ablation on the locked Stage A scores
               04_stageBCD_live_check  Stage B, C, freeze, D, robustness cell
               05_stageD_backtest    standalone backtest and baselines
results/       outputs of the final runs (universe, Stage A, B, C, D, robustness)
freeze/        FREEZE file, run records and file hashes (HASHES.sha256)
```

Notebooks are saved with their outputs cleared. Result tables are in `results/`.

## How to run

The notebooks are written for Google Colab and read and write on Google Drive. Run order:

1. `01_universe` (only if you want to rebuild the universe; the frozen output is in `results/universe`).
2. `02_stageA_scoring`: GPU runtime needed (Llama 3.1 8B in 4-bit; free Colab T4 was used). Reads the report PDFs, the question files and `Direction_Table.csv` from `MyDrive/LLMFA/Phase_3_Final`, writes to `MyDrive/LLMFA/sequential_run`.
3. Put the Stage A results in `MyDrive/LLMFA/Stage_A_Results`, then run `04_stageBCD_live_check` (CPU).
4. `05_stageD_backtest` and `03_stageB_ablation` (CPU) read the same locked Stage A results.

The paths are set in the settings cell at the top of each notebook.

## Keys

Keys are read from Colab Secrets and are never stored in this repository: `HF_TOKEN` (Llama download), `TAVILY_API_KEY`, `GEMINI_API_KEY`.

## Data not included

The annual-report PDFs are not in this repository. `reports/report_manifest.csv` lists them, and `reports/README.md` explains the file naming. `BAJAJ-AUTO` is the ticker; its PDFs are named `BAJAJ_AUTO_YYYY.pdf`, and the Stage A notebook therefore scored it under sector "Unknown" (see the report, limitations).

## Reproducibility

Stage A scores are hashed (`method_scores.csv`, SHA-256 starting `c3aec980`) and every later stage checks the hash. Stage B and C outputs are frozen in `freeze/FREEZE_2026-12-17_sector_fix.json` before Stage D reads any price. The freeze file also records that returns of an earlier Stage C pilot were seen before the final Stage C rerun. Stage A was rerun once more on 17 December (Part 5 only, on the saved answers) to fix the sector label of Bajaj Auto; scores are unchanged, only the "best company of each sector" portfolio changed (see the report, limitation 24). The files of the first run are in `freeze/before_sector_fix/`.

## Environment

Recorded from the notebooks on Google Colab, December 2026: Python 3.13, Tesla T4 GPU (Stage A only), CUDA 13.0. Package versions are pinned in `requirements.txt`.

- Llama weights: `NousResearch/Meta-Llama-3.1-8B-Instruct`, Hugging Face commit `d10aef7999a2b5ba950ab3974312feeedbfe0b77` (a mirror of Meta Llama 3.1 8B Instruct), loaded in 4-bit.
- Embeddings (report question retrieval): `sentence-transformers/all-mpnet-base-v2`, commit `e8c3b32edf5434bc2275fc9bab85f82640a19130`.
- Gemini (Stage C): `gemini-3.1-flash-lite`. The API returned the model version string `gemini-3.1-flash-lite` for all 51 saved answers.
- Tavily: web API, no version number.

## Install

```
pip install -r requirements.txt
```

The Colab notebooks install their own packages.

## License

See `LICENSE`. The MIT licence covers only the code, report and results written for this project.

## Model licence

The Llama 3.1 8B model weights are not included in this repository. They are used under the Llama 3.1 Community License (Meta). This project was built with Llama.
