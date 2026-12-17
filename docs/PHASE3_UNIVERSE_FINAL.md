# Phase 3 universe – final decision (28 Nov 2026)

## Rule (frozen)
The 5 largest non-financial companies by AMFI average market cap (six months ended 30 Jun 2025) in each of the 10 largest sectors (by total market cap). Applied in order: top 10 per sector scanned, first 5 passing are kept.
Filters: INR reporting; listed on or before entry (1 Oct 2025) and already listed when its latest annual report before entry became public (at least one annual report as a listed company).
**Mergers and demergers do not exclude a company.** They are recorded in an event register with date and size and flagged. Backtest prices must be adjusted for demergers, and results are re-run without flagged companies as a robustness check. (`EVENT_EXCLUSION = False` in the notebook; True gives a size-based exclusion rule.)
Reports: FY2018–FY2025 where they exist (Ind AS from FY2018). Late-listed companies keep their place; earlier years stay missing.
Entry 1 Oct 2025, sell 1 Oct 2026. Same 50 for the 1-, 3- and 5-year cohorts; in each cohort a company is used only if it was listed by that cohort's entry date (cohort-building step), so the longer cohorts have fewer than 50.

## Final 50
IT: TCS, WIPRO, TECHM, LTM, PERSISTENT
Oil & Gas: RELIANCE, ONGC, COALINDIA, IOC, BPCL
Capital Goods: HAL, BEL, ABB, SIEMENS, MAZDOCK
Autos: MARUTI, M&M, TMPV, BAJAJ-AUTO, HYUNDAI
FMCG: HINDUNILVR, ITC, NESTLEIND, VBL, BRITANNIA
Healthcare: SUNPHARMA, DIVISLAB, CIPLA, TORNTPHARM, MAXHEALTH
Power: NTPC, POWERGRID, ADANIPOWER, ADANIGREEN, TATAPOWER
Metals & Mining: ADANIENT, JSWSTEEL, HINDZINC, TATASTEEL, VEDL
Telecom: BHARTIARTL, INDUSTOWER, BHARTIHEXA, IDEA, TATACOMM
Consumer Services: DMART, ETERNAL, TRENT, INDHOTEL, NAUKRI

## Change vs the 50 already downloaded (FY2021–25)
Keep 43. Remove 7: CGPOWER, EICHERMOT, TVSMOTOR, GODREJCP, UNITDSPR, HINDALCO, ITI (all still pass the rules; pushed below rank 5 by larger companies).
Add 7: SIEMENS, TMPV, HYUNDAI, HINDUNILVR, NESTLEIND, VEDL, BHARTIHEXA (download FY2018–FY2025).
Download FY2018–FY2020 for the 43 kept companies (about 129 reports).

## Companies with fewer than 8 reports (listing date)
MAZDOCK (Oct 2020), ETERNAL (Jul 2021), BHARTIHEXA (Apr 2024), HYUNDAI (Oct 2024). Reported as a cost of the pure market-cap rule.

## Event flags (stay in the universe)
Major: SIEMENS (demerger 7 Apr 2025), TMPV (record 14 Oct 2025, announced 4 Mar 2024), VEDL (record 1 May 2026, announced 29 Sep 2023).
Borderline, size not yet measured: ABB (Dec 2019), TATACOMM (Sep 2019), LTM (Nov 2022 merger), INDUSTOWER (Nov 2020 merger), MAXHEALTH (Jun 2020 merger), IDEA (Aug 2018 merger). Use the share-swap ratio for mergers.
Price adjustment needed: TMPV (Oct 2025), VEDL (May 2026), HINDUNILVR (Dec 2025), RELIANCE (Jul 2023), ITC (Jan 2025), SIEMENS (Apr 2025).

## Open items
- Verify TMPV / VEDL announcement dates against exchange filings.
- Measure size for the six borderline events.
- Freeze: copy the Cell 9 fingerprint into the README.
- Notebook: LLMFA_Phase3_Universe_Builder_FINAL.ipynb (inputs: AMFI xlsx, Nifty 500 csv, optional NSE/BSE corporate-action CSVs).
