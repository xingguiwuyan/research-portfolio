# Research & Valuation Portfolio — SUN Chuanchang

MSc Finance, HKUST (graduating Nov 2027) · seeking **Shenzhen & Hong Kong finance / FP&A / corporate treasury / operations internships** (**available immediately, 5 days/week full-time for 3–6 months**) · csunaw@connect.ust.hk

**Start here — one-page summary:** [portfolio_summary.pdf](portfolio_summary.pdf)

Six work samples, built to show analytical output and process discipline rather than coursework: one AI/robotics commercialization comp, one EV overseas financial comp, one valuation model, one reconciliation pack, one macro note, and one investment memo. Each one states its own assumptions, so a reader can disagree with a number and see exactly where it came from.

| Work sample | What it shows | Format |
|---|---|---|
| [SUN_CC_AI_Robotics_Comp.xlsx](SUN_CC_AI_Robotics_Comp.xlsx) | FY2024 Horizon Robotics (9660.HK) vs. UBTECH (9880.HK) AI chip vs. robotics margin, R&D burn, cash runway & DSO analysis | Excel, 2 sheets |
| [SUN_CC_EV_Overseas_Comp.xlsx](SUN_CC_EV_Overseas_Comp.xlsx) | FY2024 BYD vs. XPENG overseas revenue mix, gross margin, R&D intensity, cash & receivables comparison | Excel, 2 sheets |
| [LiNing_2331HK_Valuation_Model.xlsx](LiNing_2331HK_Valuation_Model.xlsx) | 5-year FCFF DCF, WACC build-up, 5×5 sensitivity, trading comparables | Excel, 3 sheets |
| [SUN_CC_Reconciliation_Sample.xlsx](SUN_CC_Reconciliation_Sample.xlsx) | Bank-to-book reconciliation of 40 transactions: VLOOKUP matching, formula-driven status, exceptions log, in-transit item; four seeded defects traced and resolved | .xlsx with SOP tab |
| [macro_memo.pdf](macro_memo.pdf) | China PPI vs CPI and Hong Kong's imported rate path: 3 charts, 3 conclusions, monitoring list | 3-page PDF |
| [bolivia_investment_memo.pdf](bolivia_investment_memo.pdf) | Measuring inflation in a pegged economy and sizing a two-factor hedge | 1-page PDF |

## 1. BYD vs. XPENG — EV overseas financial comparison
- Side-by-side FY2024 comparison of two Chinese EV exporters from public annual filings: overseas revenue share, vehicle gross margin, R&D ratio, net cash / working-capital and receivables turnover.
- Built to benchmark export profitability and treasury discipline across pure-EV OEMs.

## 2. Li Ning (2331.HK) — valuation model
- Base year FY2024A from company annual results; FY2025E–FY2029E are my assumptions, all inputs live in blue cells.
- WACC 9.77% (rf 2.5%, ERP 7.0%, beta 1.20, cost of debt 4.5%, D/V 15%), terminal growth 2.5%.
- Output: EV RMB 41.9bn, equity RMB 50.4bn, **HK$21.17 per share vs HK$18.50 market price (+14.4%)**; the sensitivity grid spans WACC 7.5–9.5% and g 2.0–4.0%, and shows where the thesis breaks.
- Reproduce: `python build_model.py` (openpyxl); recalculate with LibreOffice.

## 3. Macro note — "China reflation is upstream, Hong Kong's policy is imported"
- China Oct-2026 CPI +0.7% y/y against PPI +5.7% y/y: pricing power sits upstream, consumer brands face price parity.
- HKMA base rate 4.25% held with the Fed; the LERS imports US policy even as HK GDP decelerates (5.9% → 4.3% → 5.2%).
- Conclusion: screen China on gross-margin direction and cost pass-through, Hong Kong on domestic demand rather than rate-sensitive sectors.
- Reproduce: `python gen_macro_memo.py` → HTML → PDF. Charts are hand-built SVG, no chart library.

## 4. Bolivia — inflation measurement and hedging
- In a dollarised, pegged economy the CPI understates the inflation an investor actually bears; the adjustment runs through FX access and shortages.
- Method: decompose CPI against the GDP deflator, test transmission through the parallel FX premium and reserve coverage, then size a two-factor hedge.
- Reproduce: `python gen_bolivia_memo.py`; the [markdown version](bolivia_investment_memo.md) is ready to paste into a note.

## 5. Bank-to-book reconciliation — operations sample
- 40 bank transactions against a book ledger; the book side is deliberately broken four ways: an unrecorded bank fee (TRX-1005), an unidentified receipt parked in suspense (TRX-1016), a keying error of HK$360 (TRX-1009) and a duplicated entry (TRX-1013), plus one in-transit deposit (TRX-1041) that is book-only.
- Matching and status are formula-driven, not typed: `VLOOKUP` against the ledger, `ABS(variance) > 0.5` as the exception test, `COUNTIF` to catch duplicates, `COUNTIF/SUMPRODUCT` roll-up on the overview tab. Change one number and the exception list re-sorts itself.
- The exceptions log carries owner, cause, action and ageing; the SOP tab states the daily cut-off, the four-eyes check and the escalation path for items older than two days.
- What it shows: I can build the control, not only the model — the same habit as voucher coding, two-set reconciliation and the daily cash-flow report at Shandong Yonghe Food.

## How this connects
The valuation, macro, and inflation pieces examine how to value and discount cash-flow streams; the EV overseas comparison benchmarks export-driven OEM margins and working capital; and the reconciliation pack demonstrates daily financial control discipline.

## Notes
- Data: Public FY2024 company filings (Horizon Robotics, UBTECH, BYD, XPENG, Li Ning), National Bureau of Statistics of China, HKMA, HK GDP by quarter. Peer multiples and forward assumptions are illustrative and editable.
- These are portfolio exercises, not investment advice.
- Contact: csunaw@connect.ust.hk
