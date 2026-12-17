# LLMFA Phase 3: working protocol (v5, 2026-11-28)

v4 is locked and unchanged. Phase 3 is new cells and methods added on top of it, uploaded later.

Legend: **[Decided]** chosen by the user. **[Claude-decided]** the user delegated the choice on 2026-11-28; the user can still change it. **[Default]** proposed value treated as approved unless the user objects. **[Open]** needs the user. **[User-reported]** stated by the user, not checked by Claude.

Related files: `PHASE3_DATA_WINDOW.md` (why FY2018 onwards), `scoring_item_table.csv` / `.md` (the 35 scoring items).

## 1. Faculty's 3 instructions [Given]
1. Backtest using FY reports up to 2025, assume invested, check the result, compare with S&P 500, Nifty 50 and other key indexes.
2. Add more methods (an evaluation layer such as a sentiment model); sort companies, select top K, compare with indexes.
3. Ablation: value score per question over the 22 questions + 6 API questions.

## 2. Data and universe
- [Decided] Reports FY2018 to FY2025 (about 400), consolidated only, `SYMBOL_YYYY.pdf`. Reason: Ind AS applies to all listed non-financial companies from FY2018.
- [Decided] Source: official company websites; exchange annual-report filings as fallback. Keep `report_manifest.csv` (symbol, FY, URL, publication date).
- Status: 250 PDFs (FY2021 to FY2025) in hand. FY2018 to FY2020 (about 150) still to download. [Claude-decided] Download order FY2020, then FY2019, then FY2018; start stage 1 on FY2021 to FY2025 meanwhile.
- [Decided] Universe: top 5 per sector, 10 sectors, 50 companies, by the AMFI list of 30 June 2025 (average market cap Jan to Jun 2025). Fixed for every cohort.
- [User-reported] Merger/demerger check re-run, dataset clean. Frozen universe output: `universe/outputs/phase3_universe_50_FROZEN_2026-11-26-2/` (confirm it is the latest run).
- [Default] A company is in a cohort only if listed before the entry date and the report plus prior-year comparative exist. Missing years stay missing.
- [Decided] No fixed minimum number of answerable items. [Claude-decided] All cohorts are kept even when early cohorts have 1 to 2 years of data; report the number of answerable items per cohort.

## 3. Flow
Stage 1 first (all 50, every cohort), then stage 2 (shortlist only).

## 4. Entry, prices and returns
- [Decided] Entry date: 1 October of the report year, using the latest report published before that date. A cohort = the 50 companies scored on one such date; the horizon is how long they are held.
- Scoring uses only information up to the day before the trade.
- [Decided] Price source: yfinance adjusted prices (NSE tickers, `.NS`); spot-check about 10 prices against NSE official data and report it.
- [Default] Buy at the close of 1 October (next trading day if closed). Exit at the close on the same date at the end of the horizon. Return = adjusted close ratio minus 1 (total return in INR). Equal weight, buy and hold.
- [Decided] Costs from Groww's official charges, converted to a percentage plus any flat fee. [Open: user to send the charges and an assumed trade size per stock] Report before and after costs; taxes ignored and stated; today's charges used for old cohorts.

## 5. Stage 1 specification [Decided]
```
For each cohort and each of the 50 companies:
  1. Load verified variables from reports published before the entry date
     (v4 extraction; web-override route OFF for scoring runs)
  2. Compute metrics per scoring_item_table.csv
  3. Number part : direction-adjusted metric
  4. Tone part   : Llama answer -> ProsusAI/finbert (not direction-flipped)
  5. Normalise each part twice:
       S_all    : percentile across all 50 (overall top-K)
       S_sector : rank within the sector (best per sector)
  6. Item score = mean(number, tone), or the part that exists
  7. S1_all, S1_sector = mean of available items out of 29 (22 Q + 7 charts)
  8. Numeric-only baseline N = mean of number parts only
  9. Save one row per company with every item score
     -> results/stage1/stage1_scores_cohort_YYYY.csv
```
- [Decided] 35 items equal weight 1/35 (stage 1 uses 29, stage 2 adds the 6 live).
- Item types: 21 questions number + tone; Q4 tone (number if disclosed); Q7 tone (number if extracted); Q18 tone only [Decided]; Q22 auditor flag only, no tone [Decided]; 7 charts number only; 6 live tone only.
- [Decided] Q20 = incremental ROCE (change in EBIT / change in capital employed; capital employed = total assets minus current liabilities).
- [Decided] Sentiment model ProsusAI/finbert; chunks of at most 512 tokens, averaged. Robustness: one alternative financial sentiment model.
- [Claude-decided] Pin FinBERT by its Hugging Face revision (commit hash) and record it in the run configuration.
- [Default] Ties average rank; missing excluded from ranking; fewer than 3 companies with a value in a sector makes that item missing for the sector version; fewer than 2 years of data makes the question missing; negative-equity rule (equity ratios missing, flag).
- [Default] Caps: cash conversion 150 percent, interest cover 20x, current ratio 2, quick ratio 1, cash ratio 0.5.
- [Decided] Web-override route off for scoring runs; accuracy of the pipeline as used is reported separately from v4's 96.96 percent. Optional flag-only web cross-check.
- [Claude-decided] No new extraction cells in the first version: if v4 does not extract other income, exceptional items, PBT or payables, Q7 is tone only and Q13 uses DSO, DIO and NWC/revenue (no cash conversion cycle).
- [Claude-decided] Q21 is computed from the annual report only (EPS, DPS, share counts). If unavailable, the number part is missing (tone only).
- [Claude-decided] Q16: multiple at each past fiscal-year-end price using that year's reported values; median over available years (at least 3, else missing); peers are the other companies of the same sector in the 50.
- [Claude-decided] Run v4 once per cohort per company with only the reports up to that year in the folder (about 400 company-cohort runs, about 8,800 narrations); save each result to disk as it finishes. Start with a pilot of 2 company-cohorts (one large report) to time it.
- [Claude-decided] Blind scoring: scoring notebooks never load return data. Do not open the backtest or returns notebook until the protocol is frozen.

## 6. Stage 2
- [Decided] Tavily retrieves dated sources (start_date and end_date set by the code; end_date = entry date). Gemini answers only from the retrieved text. Save every snippet with its date.
- [Claude-decided] Windows: 12 months before entry for L1 to L3 (sector questions), 30 days for L4 to L6 (company questions).
- [Claude-decided] Searches: one per question with company and sector filled in; a second company-focused search for L4 to L6. Up to 10 results each. Drop undated results. Cache by (company, date, question).
- [Claude-decided] Gemini prompt: research_date = entry date; use only the provided sources dated on or before the research date; cite snippet ids; if evidence is insufficient say so (item missing, not neutral). Supply the entry-date price for valuation points. Temperature 0; pin the model version; save raw outputs.
- [Claude-decided] Shortlist = top 20 by S1_all plus the best company of each sector by S1_sector (at most 30). Final score = mean of all available item scores out of 35.
- [Claude-decided] Run stage 2 on all cohorts; label cohorts before each model's knowledge cutoff as possibly contaminated. [Open: Gemini model name and its stated cutoff]
- Live questions 1 to 3 are sector-level; 4 to 6 are company-specific.

## 7. Backtest design
- [Decided] Horizons: 6 months, 1 year, 3 years, 5 years. [Open: modifications the user will send]
- [Decided] Headline: FY2025 cohort (scored 1 Oct 2025; 6-month and 1-year results). 3-year from the Oct 2023 cohort, 5-year from the Oct 2021 cohort; older cohorts are supporting backtests with the universe-hindsight limitation stated.
- [Decided] Two portfolios: overall top K (S1_all; several may come from one sector) and best company of each sector (S1_sector). K = 5, sensitivity at 3 and 10.
- [Decided] Indexes: Nifty 50, Sensex, Nifty 500 (total return where available); matching sector index for the sector portfolio. [Claude-decided] If Sensex total return is unavailable, show price return, clearly labelled. S&P 500: decided later (recommendation: add in INR as a supplementary line).
- Other comparisons: random top-K, equal-weight all 50, numeric-only baseline N.
- Main statistic: rank correlation between score and forward return; quintile spread; top-K vs index. Block bootstrap intervals; permutation test for the single FY2025 cohort. No significance claim if the interval includes zero.
- [Claude-decided] Nothing is tuned. FY2018 to FY2020 cohorts are used only to check backtest code; FY2021 onwards cohorts are run once after the freeze.
- [Claude-decided] Freeze (hash and commit) after stage 2 is specified and horizons are settled, before any return data is opened.
- Robustness: sector-median-adjusted overall portfolio; stage-2 weight sensitivity (0, 17, 30 percent); 22-question-only score (no charts).

## 8. Leakage controls
- Prices, market cap and valuation values are as of the entry date. Statement values are as first reported in the cohort's own reports.
- Q22 tone not scored.
- Llama and Gemini training knowledge cannot be removed; label older cohorts possibly contaminated.

## 9. Ablation
Leave-one-out over the 35 items and over the blocks (number, tone, charts, stage 2): re-rank, measure change in rank correlation and in top-K return, with confidence intervals. Weights are not changed after the ablation on the same test data.

## 10. Limitations to state in the paper
- The 2025 universe is chosen with hindsight for earlier cohorts. The FY2025 1-year result does not have this problem.
- Charts repeat the variables of Q1 to Q16, so those topics carry about double weight.
- Small sample, one market, overlapping horizons.
- LLM training-knowledge leakage in older cohorts.
- v4's known bugs carry through; v4 accuracy figures do not cover FY2018 to FY2022 or the web-off setting.
- Costs are an assumption; taxes ignored.

## 11. One-sentence claim
[Open: decided later] Draft: we test whether scores from an auditable LLM-assisted pipeline rank Indian large-cap stocks by later returns, and which components carry any signal.

## 12. Still open (only the user can supply)
Groww charges and trade size; horizon modifications; Gemini model name (and its stated cutoff); S&P 500 decision; claim sentence; FY2018 to FY2020 downloads and manifest; accuracy sample check (about 200 values) and cross-year check; bug-impact table; pilot timing run; check that v4 extracts other income, exceptional items, PBT and payables; protocol freeze.
