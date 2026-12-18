# LLM-based scoring of annual reports of 50 Indian large-cap companies, and a backtest of the picks

**An evaluation of whether an LLM scoring pipeline over annual reports picks stocks that beat Nifty 50 and Nifty 500.**

Author: Ankit Jangir · Report date: 17 December 2026

> **Not investment advice.** This is a research and engineering project. Nothing here is a recommendation to buy or sell any security. Past returns over two short windows say nothing about future returns.

---

## 1. Summary

I built a pipeline that reads 395 annual reports of 50 Indian large-cap companies, scores each company on 29 fundamental items with a locally run LLM (Llama 3.1 8B), locks the scores, and then tests whether the highest-scored companies beat Nifty 50 and Nifty 500 over the following one and three years.

**Headline result (how many times better than the index, equal-weight, buy and hold):**

| Window | Top 5 vs Nifty 50 | Top 5 vs Nifty 500 | Top 3 vs Nifty 50 | Top 3 vs Nifty 500 |
|---|---:|---:|---:|---:|
| Cohort 2025, 1 year | 1.24x | 1.17x | 1.07x | 1.01x |
| Cohort 2025, 1-year peak (ceiling, not a return) | 5.3x | 6.3x | 3.6x | 4.2x |
| Cohort 2023, 3 years | 4.1x | 2.3x | 2.0x | 1.1x |

In the 1-year window both indexes fell (Nifty 50 -9.7%, Nifty 500 -4.7%) while the top 5 rose 11.6%, about 21 percentage points ahead of the Nifty 50 and 16 ahead of the Nifty 500. The top 3 fell 3.8%, less than both indexes. Because the index return was negative, the 1-year x figures are ratios of ending values, not ratios of returns (see section 6.1). In the 3-year window the top 5 returned +60.8% against +14.8% (Nifty 50) and +26.7% (Nifty 500).

**What this does and does not show**

- **Shown:** the top 5 beat both Nifty 50 and Nifty 500 in every window tested, and this survives dropping any single stock, using medians, and removing the six companies with demergers or price-adjustment events.
- **Not shown:** that the score picks winners. The *lowest*-scored 5 companies did about as well as the top 5; the equal-weight average of all 50 companies beat both indexes in 2023; the rank correlation between score and later return is *negative* (-0.16 to -0.23, with intervals that include 0); the 2023 top-5 result rests heavily on one stock (BEL); and a live-news check with Gemini added nothing reliable.
- **Fair summary:** a careful, leak-controlled, fully audited evaluation pipeline over a strong universe in two periods. It is **not** evidence of a trading edge. Two cohorts and 50 companies are a small sample.

---

## 2. Research question

Can an LLM that reads a company's annual report, answers a fixed set of fundamental-analysis questions about it, and combines the answers with numbers computed from the financial statements, rank companies so that the top of the ranking earns more than the index afterwards?

Secondary questions: which questions in the score matter for returns (ablation); does adding live news at the entry date (retrieved with date limits, answered by a second LLM) improve the top picks.

## 3. Data

### 3.1 Universe

- The **5 largest non-financial companies in each of 10 sectors** by AMFI average market capitalisation, January to June 2025 (AMFI list dated 30 June 2025): **50 companies**.
- Sectors: IT, Oil & Gas, Capital Goods, Autos, FMCG, Healthcare, Power, Metals & Mining, Telecom, Consumer Services.
- Selection is by market cap only, no performance information. Financial Services are excluded (different statements). Companies that report in USD (Infosys, HCL Tech) are excluded.
- Listing rule: a company must be listed by the entry date and already listed when its latest annual report became public (period end + 120 days). Siemens Energy India fails this rule.
- After the first run seven companies fell below rank 5 and were replaced, which gives the final list below.

| Sector | Companies |
|---|---|
| IT | TCS, WIPRO, TECHM, LTM, PERSISTENT |
| Oil & Gas | RELIANCE, ONGC, COALINDIA, IOC, BPCL |
| Capital Goods | HAL, BEL, ABB, SIEMENS, MAZDOCK |
| Autos | MARUTI, M&M, TMPV, BAJAJ-AUTO, HYUNDAI |
| FMCG | HINDUNILVR, ITC, NESTLEIND, VBL, BRITANNIA |
| Healthcare | SUNPHARMA, DIVISLAB, CIPLA, TORNTPHARM, MAXHEALTH |
| Power | NTPC, POWERGRID, ADANIPOWER, ADANIGREEN, TATAPOWER |
| Metals & Mining | ADANIENT, JSWSTEEL, HINDZINC, TATASTEEL, VEDL |
| Telecom | BHARTIARTL, INDUSTOWER, BHARTIHEXA, IDEA, TATACOMM |
| Consumer Services | DMART, ETERNAL, TRENT, INDHOTEL, NAUKRI |

### 3.2 Reports

- **395 annual reports** (FY2018 to FY2025), named `SYMBOL_YYYY.pdf` where YYYY is the year the financial year ends. 395 of 400 possible; 47 companies have all 8.
- Five reports are unavailable: HYUNDAI FY2018 to FY2020 (listed October 2024), ETERNAL FY2018 (private before July 2021), NESTLEIND FY2023 (one 15-month period to March 2024).
- **Report PDFs are not in this repository** (copyright and size).

### 3.3 Cohorts

| Cohort | Entry date | Reports used | Companies | Return window |
|---|---|---|---:|---|
| 2025 | 1 October 2025 | up to FY2025 | 50 | 1 year (exit 1 October 2026) |
| 2023 | 3 October 2023 (first close on or after 1 Oct) | up to FY2023 | 48 | 3 years (exit 1 October 2026) |

- A report counts as public four months after its period end, and only reports published before the entry date are read. Prices after entry are never used by Stage A. Stage A uses no prices at all.
- HYUNDAI and BHARTIHEXA were not yet listed in 2023 and are left out of that cohort.
- A 2021 cohort (5-year window) was planned in the universe design but **was not run**.

## 4. Method

The work is split into four stages. Stage A is locked before any return was computed.

### Stage A: scoring (locked)

- **Reading:** each report is parsed to statements and narrative; **Llama 3.1 8B** (run locally, no web access) picks the statement rows and writes answers to 22 fixed fundamental-analysis questions over retrieved report passages. A separate call scores each answer from 0 to 100 (probability-weighted). A separate Llama call scores the tone of the Management Discussion.
- **Items:** 22 questions (Q01 to Q22) and 7 charts (C1 to C7) = **29 items, equal weight (1/29 each)**. Four price-based questions (Q15 to Q18) and chart C7 are empty because prices are switched off, so **24 items are effective**. Charts reuse the Q01 to Q16 variables, so those variables count about double.
- **Item score** = mean of a number part (computed from the statements, direction set by a fixed table) and a tone/answer part.
- **Final score:** FINAL = 0.5 x CORE + 0.5 x TEXT, where CORE = mean(number coverage, financial-strength score [Piotroski/Altman]) and TEXT = mean(question answers, report tone). Each of the four parts is 25% of the final score.
- **Locked:** the scores file (`method_scores.csv`, SHA-256 starting `c3aec980`) is hashed and every later stage checks it. This is the file from the 17 December rerun that fixed the Bajaj Auto sector label (limitation 24); the earlier file (starting `a829e0a0`) has the same scores and differs only in the sector column.

### Stage B: ablation

- *Score ablation:* score variants (numbers only, text only, financial strength only, etc.) and how the top 5 changes.
- *Return ablation:* for each of the 24 items and each topic group, remove it from the 29-item score, re-rank all companies, take the new top 5, and record the change in the top-5 return and in the rank signal (Spearman correlation of score with later return over all companies, with a bootstrap interval).

### Stage C: live news check (Tavily + Gemini)

- Applied to the **Stage A top 5** of each cohort, to pick a top 3 using live information at the entry date.
- Six questions (3 about the sector, 3 about the company). Search results are limited by start and end dates (end = entry date minus 1 day; 365 days for sector questions, 30 days for company questions), topic "news". Results that are undated, dated after entry or that mention a later date are dropped, as are results that are off-topic (must name the company or the sector). The company name is replaced by "Company X".
- Answers by **`gemini-3.1-flash-lite`** (stated knowledge cutoff January 2025), temperature 0, no tools, JSON output with a score from 0 to 100 and whether the evidence was enough. Missing evidence counts as a missing item. A company with fewer than 3 live items or fewer than 2 company items is flagged low-evidence and ranked below unflagged companies.
- Everything is frozen with SHA-256 hashes (`FREEZE.json`) before Stage D.

### Stage D: returns backtest

- **Portfolio:** equal weight. 100 rupees is split equally across the k picks and compared with 100 rupees in the index. Buy and hold. No costs or taxes.
- **Entry / exit:** first close on or after 1 October (2023 cohort: 3 October 2023); exit 1 October 2026.
- **Prices:** company prices are adjusted for dividends and splits; the indexes (^NSEI, ^CRSLDX) are price-return indexes that exclude dividends, so they understate index returns by roughly 1 to 1.5% a year.
- **"x times better":** portfolio return divided by index return when the index return is at least 5%. Where the index return is below 5% (including negative), the figure is the ratio of ending values and is marked `*` in the data files.
- **Peak:** the highest close inside the window compared with the entry close, averaged across the picks. It is a best-case ceiling that cannot be earned, because every stock would have to be sold at its own high.
- **Baselines and tests:** all 50 equal weight, all except event companies, random same-size portfolios (5,000 draws), the lowest-scored 5, quintiles of the score, a K sweep (top 1 to 10), simple one-item rules (revenue growth, profitability, debt), a 365-day momentum rule, bootstrap intervals, Spearman rank correlation.

## 5. Reproducibility and leak controls

- Stage A never uses prices. Reports are read only if published before the entry date.
- Scores locked with hashes before any return was computed; later stages verify the hashes.
- Stage C restricts search dates, removes post-entry text, hides the company name and uses a model without browsing tools. Frozen before Stage D.
- API keys are kept in Colab Secrets (`HF_TOKEN`, `TAVILY_API_KEY`, `GEMINI_API_KEY`). **No key is in this repository.**
- Run order: Stage A notebook, then `LLMFA_STAGE_BCD.ipynb` (Stage B scores, Stage C, freeze, Stage D), then the backtest and ablation notebooks. The robustness table is a cell in the Stage B/C/D notebook.

| Notebook | Purpose |
|---|---|
| `LLMFA_STAGE_A_FULL_RUN.ipynb` | Stage A scoring (GPU needed) |
| `LLMFA_STAGE_BCD.ipynb` | Stage B variants, Stage C live check, freeze, Stage D returns, robustness cell |
| `LLMFA_STAGE_A_BACKTEST_v2.ipynb` | Standalone backtest and baselines on the locked scores |
| `LLMFA_STAGE_A_ABLATION_RETURNS.ipynb` | Ablation of each question's effect on return |
| `LLMFA_Phase3_Universe_Builder_FINAL.ipynb` | Builds the 50-company universe |

## 6. Results

### 6.1 Top 5 and top 3 against the indexes

Index returns: cohort 2025, 1 year: Nifty 50 -9.7%, Nifty 500 -4.7% (both fell). 1-year peak: +6.0% and +5.1%. Cohort 2023, 3 years: +14.8% and +26.7%; 3-year peak: +34.8% and +42.0%.

| Window | Portfolio | Return | vs Nifty 50 | vs Nifty 500 |
|---|---|---:|---:|---:|
| 2025, 1 year | Top 5 | +11.6% | 1.24x* | 1.17x* |
| 2025, 1 year | Top 3 | -3.8% | 1.07x* | 1.01x* |
| 2025, 1-year peak | Top 5 | +32.0% | 5.3x | 6.3x |
| 2025, 1-year peak | Top 3 | +21.6% | 3.6x | 4.2x |
| 2023, 3 years | Top 5 | +60.8% | 4.1x | 2.3x |
| 2023, 3 years | Top 3 | +29.1% | 2.0x | 1.1x |
| 2023, 3-year peak | Top 5 | +107.5% | 3.1x | 2.6x |
| 2023, 3-year peak | Top 3 | +69.6% | 2.0x | 1.7x |

`*` = the index return was below 5%, so the figure is the ratio of ending values (100 rupees in the portfolio vs 100 rupees in the index). In the 1-year window both indexes fell while the top 5 rose; in plain terms the top 5 was +11.6% against -9.7% (Nifty 50) and -4.7% (Nifty 500).

**All portfolios in one table** (equal weight, buy and hold; 1 year = cohort 2025, 3 years = cohort 2023; peak = best-case ceiling, not a return):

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

**The picks (best score first):**

- 2025 top 5: BRITANNIA, HINDZINC, CIPLA, ABB, TORNTPHARM (top 3: the first three).
- 2023 top 5: MAXHEALTH, CIPLA, BRITANNIA, BEL, TATAPOWER (top 3: the first three).

**Reading the peak rows.** The 5.3x and 6.3x numbers compare the picks' average *peak* with the index's *peak*. They are not what a buyer would earn. On an ending-value basis the 1-year top 5 was 1.24x Nifty 50 and 1.17x Nifty 500.

### 6.2 Baselines: the top 5 is not clearly better than simple alternatives

Return at the end of the window:

| Portfolio | 2025, 1 year | 2023, 3 years |
|---|---:|---:|
| Stage A top 5 | +11.6% | +60.8% |
| All 50 companies, equal weight | -3.0% | +55.5% |
| All except the 6 event companies | +0.1% | +63.2% |
| **Lowest-scored 5** | **+10.8%** | **+73.7%** |
| Nifty 50 / Nifty 500 | -9.7% / -4.7% | +14.8% / +26.7% |

- In 2023 the equal-weight average of all 50 (without event companies) did slightly better than the top 5, and the lowest-scored 5 did better than the top 5. At the peak the lowest 5 also did better (2023: +121.1% vs +107.5%; 2025: +34.3% vs +32.0%).
- **Random portfolios:** a random 5 from the 50 was beaten by the top 5 about 93% of the time in 2025 (p = 0.07) and only about 61% of the time in 2023 (p = 0.39). Neither is conventional significance.
- **Rank correlation (score vs later return, all companies):** 2023 3-year -0.16, 2023 peak -0.23, 2025 1-year -0.17, 2025 peak -0.19. Every 95% interval includes 0. The sign is negative, not positive.
- **Quintiles:** the lowest fifth did better than the top fifth in 2025 (+11.1% vs -1.8% in one version of the table). In 2023 the top fifth was ahead by 12 points at the end but behind at the peak.
- **Why the top 5 still beat the indexes:** the 50-company universe was strong. In 2023, 85% of the companies had positive returns and the median was about +45%; in 2025 the median was about -5%. Any 5-stock selection from it, apart from the weakest, tended to beat Nifty 50 and, in 2023, Nifty 500.

### 6.3 Robustness of the top 5 (return at the end)

| View | 2025, 1 year (Nifty 500 -4.7%) | 2023, 3 years (Nifty 500 +26.7%) |
|---|---:|---:|
| As reported (mean of the picks) | +11.6% | +60.8% |
| Median of the picks | +17.4% | +34.9% |
| Capped at the 5th/95th percentile of all 50 | +11.6% | +57.5% |
| Without the best stock | +5.8% (TORNTPHARM out) | +30.6% (BEL out) |
| Without the worst stock | +19.2% | +73.3% |
| Worst case of dropping any one pick | +5.8% | +30.6% |
| Event companies removed, re-ranked | +11.6% (same five) | +60.8% (same five) |

- The top 5 beat both indexes in **7 of 7 views in both cohorts**, and in all five drop-one cases.
- **The 2023 margin is thin without BEL:** the top 5 falls to +30.6%, about 1.1x Nifty 500. BEL alone (+181.8%) drives much of the 2023 result.
- **The top 3 is fragile.** Using the median or dropping its best stock, it falls behind both indexes in both cohorts (2025 top 3: median -10.3%, without HINDZINC -14.5%; 2023 top 3: median +16.9%, without MAXHEALTH +13.9%).

### 6.4 Which questions matter (return ablation)

Base: the 29-item score, which has a different top 5 from the final Stage A score (2023: ABB, M&M, SIEMENS, DIVISLAB, TCS; 2025: SIEMENS, BHARTIHEXA, ADANIPOWER, SUNPHARMA, M&M). Each row removes one item and shows the change in the top-5 return in **percentage points**. Negative = the question was helping the return.

| Item | What it measures | 3-yr end | 3-yr peak | 1-yr end | 1-yr peak | Avg change |
|---|---|---:|---:|---:|---:|---:|
| Q02 | Profit growth vs revenue growth | -34.4 | -26.2 | -0.6 | -0.6 | -15.4 |
| C2 | Chart: profitability and capital e | 0.0 | 0.0 | -11.1 | -12.3 | -5.9 |
| Q05 | Margins | 0.0 | 0.0 | -10.9 | -9.7 | -5.2 |
| Q22 | Governance red flags | -21.1 | -13.4 | +7.3 | +8.2 | -4.8 |
| Q08 | Cash conversion | -12.2 | -5.6 | 0.0 | 0.0 | -4.4 |
| Q03 | Earnings stability | 0.0 | 0.0 | -2.3 | -3.8 | -1.5 |
| C1 | Chart: revenue and profit growth | 0.0 | 0.0 | -1.9 | +0.9 | -0.2 |
| Q07 | Profit quality (operations vs othe | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Q10 | Debt | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| C4 | Chart: debt and financial safety | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Q20 | Capital allocation | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| C3 | Chart: cash flow and earnings qual | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| C6 | Chart: latest year vs previous yea | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Q01 | Revenue growth consistency | 0.0 | 0.0 | +2.7 | -0.5 | +0.5 |
| Q04 | Revenue concentration | 0.0 | 0.0 | +2.7 | -0.5 | +0.5 |
| Q13 | Inventory and receivables | 0.0 | 0.0 | +2.7 | -0.5 | +0.5 |
| Q21 | Shareholder returns (EPS, dividend | +3.1 | -0.1 | 0.0 | 0.0 | +0.7 |
| Q11 | Interest coverage | +3.1 | -0.1 | 0.0 | 0.0 | +0.7 |
| Q14 | Latest year vs previous year | 0.0 | 0.0 | +10.3 | +9.2 | +4.9 |
| Q12 | Liquidity | 0.0 | 0.0 | +10.3 | +9.2 | +4.9 |
| Q19 | Valuation outlook: stress test | 0.0 | 0.0 | +10.3 | +9.2 | +4.9 |
| Q06 | ROE and ROCE | +13.2 | +16.1 | -3.8 | -4.1 | +5.4 |
| Q09 | Free cash flow | +25.2 | +20.5 | 0.0 | 0.0 | +11.4 |
| C5 | Chart: working capital and liquidi | +25.2 | +20.5 | +2.7 | -0.5 | +12.0 |

- **All items have equal weight (1/29)**, so the differences above come from how much each item changes who is in the top 5, not from different weights.
- **No question clearly moves the result.** None of the 24 shows a clearly non-zero change in rank signal in any window (all intervals include 0). Only 8 of 96 single-item rank-signal intervals exclude zero, with mixed signs.
- Q02 (profit growth versus revenue growth) is the only item whose removal lowers the return in all four windows (average -15.4 points), mostly because DIVISLAB (+152%) leaves the 2023 top 5.
- Q09 (free cash flow) and C5 (working capital) look harmful in 2023 (removal adds about 25 points) because TCS (-35%) leaves the top 5.
- Many rows are 0.0 because removing the item did not change the top 5. A zero does **not** mean the item is unimportant.
- Signs flip between cohorts (for example Q22 and Q06). With five stocks, one stock swap moves the return by 10 points or more, so these numbers are noisy.

### 6.5 Stage C: did live news help?

| Cohort | Stage A top 3 | Gemini live top 3 | Return (Stage A / Gemini) |
|---|---|---|---|
| 2025 (1 year) | BRITANNIA, HINDZINC, CIPLA | ABB, BRITANNIA, CIPLA | -3.8% / +2.0% (1.01x / 1.07x Nifty 500) |
| 2023 (3 years) | MAXHEALTH, CIPLA, BRITANNIA | CIPLA, MAXHEALTH, BRITANNIA | +29.1% / +29.1% (same companies) |

- Gemini changed **one stock in one cohort** (ABB for HINDZINC in 2025). That swap, not any consistent signal, explains the better 2025 result. HINDZINC was demoted by the low-evidence rule, not by a negative live score (its raw live score was the highest).
- **Evidence was thin:** about 3 sources per item; the model judged the evidence enough in 28 of 60 items; 4 of the 5 companies in cohort 2023 and 2 of 5 in cohort 2025 were low-evidence.
- The companies dropped from the top 5 returned +26.1% (2025) and +108.3% (2023), so the cut from 5 to 3 removed winners.
- **Conclusion: Stage C added no reliable value.** It is reported as a negative result.

## 7. Limitations and disclosures

**Statistical power**
1. **Two cohorts and 50 companies.** Windows overlap in time, so the two cohorts are not independent. Nothing here is statistically strong evidence.
2. **The score does not separate winners from losers** (negative rank correlation, lowest-5 did as well). The result describes a strong universe in two periods.
3. **Concentration:** the 2023 result depends on BEL; two of the 2025 top 5 (BRITANNIA, CIPLA) lost money while ABB and TORNTPHARM gained about 35% each.
4. **Many portfolios were examined** (top 1 to 10, bottom 3 and 5, quintiles, rules, ablation, robustness). All are reported, but a favourable-looking row in a long table can be chance.

**Selection and look-ahead bias**
5. **The universe is a 2025 snapshot.** Companies are the largest as of June 2025. For the 2025 cohort this is chosen before entry. For the 2023 cohort it is **survivorship and look-ahead bias**: the list is of companies that were large in 2025, and companies that fell out of the top 5 by 2025 are missing.
6. Older cohorts have fewer than 50 companies (48 in 2023).
7. **Group concentration:** Tata 5, Adani 3, Bharti 2, nine government-owned companies. Hexacom is about 70% owned by Airtel and Indus Towers is also linked.

**Model and data contamination**
8. **Llama 3.1 8B has a stated knowledge cutoff of December 2023**, after the 2023 entry date (October 2023). Stage A answers are written from retrieved report passages, which limits this, but possible training-data knowledge of 2023 and 2024 events in the 2023 cohort has not been excluded. Not tested.
9. **Gemini `gemini-3.1-flash-lite` has a stated cutoff of January 2025**, after the 2023 entry date, so Stage C for cohort 2023 is marked **possibly contaminated** in the data files. Cohort 2025 is after the cutoff.
10. **I saw the returns of an earlier Stage C pilot before the final Stage C rerun.** The pilot (cohort 2025 only) found wrong-company sources and thin evidence. Retrieval was then changed (a relevance filter, more search wordings) because of source quality, not because of returns, and the freeze file records this. Stage A scores were not changed at any point.
11. Some off-topic sources still pass the relevance filter (for example a garment-tag article listed under BRITANNIA, 2025 L5).

**Data quality**
12. **Report coverage is unbalanced:** 5 company-years are missing (section 3.2).
13. **Extraction accuracy was not fully measured.** Known issues: the NTPC report PDF is rotated; the ABB report may be the global ABB report; IDEA FY2023 and FY2024 profit-before-tax and profit-after-tax are missing; face-value warnings for CIPLA, NTPC, WIPRO, TMPV affect only price-based items (which are off).
14. **Ind AS 116** (leases) creates a break in comparability across the report period.
15. Nestlé has irregular reporting periods; ABB and VBL have December year-ends; Siemens has a September year-end.
16. Four price-based questions and one chart are empty, so 24 of 29 items are effective, and charts double-weight some variables.

**Returns method**
17. **Demergers and price events.** Market cap at selection includes pre-demerger value for TMPV, VEDL, HINDUNILVR and SIEMENS. Six companies (SIEMENS, TMPV, VEDL, HINDUNILVR, RELIANCE, ITC) need adjusted prices and a **manual price check that is not yet done**. None of them is in a top 5 or a top 3, so the headline does not depend on them, but baselines that include them do. TMPV's -54% and -61% likely reflect the demerger and not a real loss.
18. Equal weight, no transaction costs, taxes, slippage or whole-share rounding. Company prices include dividends; the indexes do not, which makes the comparison slightly favourable to the portfolios (about 1 to 1.5% a year).
19. **Event register is incomplete:** mergers into surviving candidates (LTM, INDUSTOWER, MAXHEALTH, IDEA, TATASTEEL) do not appear in exchange event lists, and six borderline events were not measured for size.
20. **Peak figures are ceilings,** not returns anyone could have earned.

**Scope**
21. Financial companies are excluded, and so are USD reporters. Results say nothing about banks.
22. The 2021 cohort (5-year window) was not run.
23. Only one Stage A model (Llama 3.1 8B) and one scoring formula were evaluated. No tuning of weights was done.
24. **Bajaj Auto sector label (found and fixed after the first results).** In the first Stage A run the symbol was read from the file name (`BAJAJ_AUTO`) while the sector map was keyed `BAJAJ-AUTO`, so Bajaj Auto got the sector "Unknown" and the "Best company of each sector" portfolio had 11 picks, not 10. On 17 December 2026, after the first Stage D numbers had been seen, `BAJAJ_AUTO` was added to the sector map and Part 5 of Stage A (scoring and top-K) was rerun on the saved answers; no Llama answer was regenerated. The final scores of all 98 company-cohort rows are identical to the first run, so the top 3, top 5 and every headline figure are unchanged. Only the sector label and the sector-relative columns changed, which affects only the "Best company of each sector" portfolio (now 10 picks): its 2025 one-year return moved from -4.9% to -7.2% and its 2023 three-year return from +57.4% to +68.5% (vs Nifty 50: 1.03x* and 4.6x; vs Nifty 500: 0.97x* and 2.6x). The random-portfolio averages moved slightly (for example -3.2% to -3.1% in 2025, one year) because they share a random seed with the rest of the backtest. The fix was made because of a naming mismatch, not to improve any result, and the freeze and run records of the first run are kept in `freeze/before_sector_fix/`. The report's other tables were unaffected.

## 8. What can and cannot be claimed

**Reasonable to state**
- A fully scripted, hash-locked, leak-controlled pipeline from 395 reports to returns.
- In both cohorts, the Stage A top 5 beat Nifty 50 and Nifty 500, and this survives single-stock removal, medians and removal of event companies.
- No single question drives the result.
- A live-news check with Gemini did not improve the picks (negative result).

**Not supported by the evidence**
- That the score predicts returns or picks winners.
- That the top 3 is better than the top 5.
- That the method would work out of sample or on other universes.
- That the 5.3x or 6.3x peak figures were returns.

## 9. Possible next steps

- More cohorts (2021, 2022, 2024), which would need new Stage A runs, to test whether the pattern repeats.
- A pre-registered rule and fixed list of portfolios before looking at returns.
- A check that Llama's 2023-period knowledge does not leak into the 2023 cohort (for example, a model with an earlier cutoff).
- Manual price check of the six event companies; measure the six borderline event sizes.
- Measure extraction accuracy on a random sample of items.

## 10. Repository layout (suggested)

```
LLMFA_GitHub/
  README.md
  LICENSE
  requirements.txt
  REPORT/LLMFA_Project_Report.md   (this file)
  docs/                            design notes (data window, plan, universe, scoring items)
  inputs/                          AMFI list, Nifty 500 list, final universe, scoring item table,
                                   Direction_Table.csv, and questions/ (the three question JSON files)
  reports/                         README and report_manifest.csv (PDFs are not included)
  notebooks/                       01_universe, 02_stageA_scoring, 03_stageB_ablation,
                                   04_stageBCD_live_check, 05_stageD_backtest
  results/                         universe, stageA, stageB_ablation, stageC_live_check,
                                   stageD_backtest, robustness
  freeze/                          FREEZE file and run records of the final run; before_sector_fix/ holds those of the first run
```

Report PDFs, price caches and API keys are **not** included.

## 11. Acknowledgements and data sources

AMFI average market capitalisation list (30 June 2025); NSE index list (sector tags only); company annual reports; Yahoo Finance prices through `yfinance`; Tavily search API; Google Gemini API; Meta Llama 3.1 8B (the weights were loaded from the NousResearch/Meta-Llama-3.1-8B-Instruct copy on Hugging Face, commit `d10aef7999a2b5ba950ab3974312feeedbfe0b77`, not from Meta's own repository).
