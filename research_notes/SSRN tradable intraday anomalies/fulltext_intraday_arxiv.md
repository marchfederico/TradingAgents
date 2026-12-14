# Full-text notes: intraday-anomaly papers hosted on arXiv

Read 14 Dec 2026 from the arXiv PDFs (pdftotext). Ten documents opened: records 1-3 read in full, the rest selectively (methods, main tables, cost sections). [G] = gross of costs, [N] = net. Bar names use start times (the 15:55 bar ends at 16:00).

Suggested shortlist order: (1) end-of-day reversal, equal-weighted and split by dollar-volume group; (2) reversal after extreme 60-minute moves; (3) same-slot continuation in the first and last half hours only; (4) 10-minute overreaction momentum; (5) opening-range breakout long. Rules (2) and (4) claim effects far above 1-4 bp per round trip but rest on weak evidence; (1), (3) and (5) are a few bp at most.

## 1. arXiv 2611.09286 — Vidovich & Zerjal, "The End-of-Day Reversal After 2019" (Nov 2026)

### Takeaway
Gross-only replication: outside the ~80 most heavily traded S&P 500 names, the day's losers beat its winners by about 3 bp over 15:30-16:00 in both 2016-2019 and 2023-Oct 2026, but the effect was zero in 2020-2022, leans on 2023, and is absent (dollar-volume-weighted) inside the heavily traded names, the ones closest to a 200-liquid-ticker universe. No net-of-cost claim is made. Read in full (15 pages).

### Cited Findings
- **Status.** Working paper (6 Nov 2026), two independent researchers, not peer reviewed; design, pre-registration, code and text were drafted by an AI model and adopted by the authors; pre-registration commit times "cannot be verified from outside"; the exclusion list is unreleased; "no outside party has yet tried" to reproduce it — [abstract, §3.4](https://arxiv.org/abs/2611.09286)
- **Costs.** "The paper does not propose a trading strategy and makes no claim net of costs." Trade prices, not quotes, are used, so the losers' return may be overstated "by up to half a spread" — [§1, §6](https://arxiv.org/abs/2611.09286)
- **Rule.** Sort on ROD3 = return from the prior close to 15:00; skip 15:00-15:30; outcome = return from 15:30 to the last trade before 16:00 (before the closing auction). Daily: rank ROD3 across stocks, scale to [-0.5, 0.5], regress the outcome on the rank by weighted least squares, weights = mean daily dollar volume over the prior calendar month. Reversal = minus the slope, the return of a zero-cost long-losers, short-winners portfolio. Also a bottom-minus-top quintile spread. No winsorizing; Newey-West, 5 lags — [§2, §3.2-3.3](https://arxiv.org/abs/2611.09286)
- **Universe.** Point-in-time S&P 500 members, 4 Jan 2016-30 Oct 2026, Alpaca consolidated-tape bars; price ≥ $5; overnight move ≤ 40%; 977 / 747 / 953 sessions in 2016-19 / 2020-22 / 2023-Oct 2026. Primary sample: excludes a fixed, unreleased list of ~80 large, heavily traded stocks the authors had studied before (~420 stocks a day remain; excluded names carry 46% / 56% / 59% of dollar-volume weight). Post-hoc "proxy" sample: drops the 80 largest by prior-month dollar volume each day — [§3.1-3.2, Table 1](https://arxiv.org/abs/2611.09286)
- **Pre-registered.** A reproduction gate (2016-19 had to show the published sign at t ≥ 2 before any later statistic was computed); the three periods; verdict rules ("weakened" needs a change with t ≤ -3; "no weakening" needs later-period t ≥ 2); eight Holm-corrected variants; four mechanism tests; a half-year stability check; a placebo; a break test. The proxy sample, the 80-largest comparison and the weighting variants came after the run and are descriptive — [§3.4, Appendices A and D](https://arxiv.org/abs/2611.09286)
- **By period [G], bp a day (t).** Primary: 3.13 (7.52) in 2016-19; -0.05 (-0.05) in 2020-22; 3.05 (2.98) in 2023-Oct 2026; 1.69 (2.27) for 2020-Oct 2026. Proxy: 2.81 (6.78); 0.16 (0.17); 3.86 (5.26). Full index: 3.40 (6.65); 0.46 (0.38); 0.74 (0.55). Primary quintile spread: 2.55 (7.27), then 2.63 in 2023-26 — [Table 2, §4.1-4.2](https://arxiv.org/abs/2611.09286)
- **By year [G], primary.** 2016-2019: 2.70, 2.65, 3.98, 3.17 (all t > 3.3); 2020: -0.82; 2021: -0.68; 2022: 1.38; 2023: 6.62 (6.05); 2024: 0.85 (0.58); 2025: 2.10 (1.05); 2026 to 30 Oct: 2.58 (0.78). 2023 supplies 56% of the 2023-26 total; the 2024-26 mean is 1.80 (1.37). All eight half-years of 2023-26 are positive — [Table 4, §4.3](https://arxiv.org/abs/2611.09286)
- **Heavily traded names [G].** Excluded list alone: 3.76 (5.27) in 2016-19, -0.09 (-0.05) in 2023-26. The 80 largest by dollar volume: 3.88 (5.74), 1.19 (0.76), 0.33 (0.18) across the three periods. Equal-weighted, the same 80 give 2.97 (2.49) in 2023-26 and the full index 3.17 (4.37); dropping the five largest stocks each day gives 2.98 (3.11) on the full index. The top five's share of dollar-volume weight rose from 13% to 27% — [§4.2, Tables 3 and 7](https://arxiv.org/abs/2611.09286)
- **Within the half hour [G].** Primary, 15:30-15:55: 2.90 (7.19), then 2.07 (2.07) in 2023-26; 15:55 to the last trade: 0.23, then 1.00 (2.18). 80 largest: 15:30-15:55 0.98, then -0.34; last five minutes 2.90 (8.43), then 0.66 (0.70). Closing-auction leg (absent from the study's data): 0.52, then 0.76 — [Table 5](https://arxiv.org/abs/2611.09286)
- **Other [G].** Placebo at 14:00-14:30 (sorted on the return to 13:30): 1.39 (2.98) in 2016-19, 0.38 (0.45) in 2023-26. From 15:30 to the next open in 2023-26, the 80 largest show -20.79 (-3.22) dollar-volume-weighted (winners keep winning) but -3.97 (-0.92) equal-weighted; proxy +6.15 (2.66). No mechanism test (index options, leveraged-ETF launches) passed — [§4.5-4.6, Tables 8-9](https://arxiv.org/abs/2611.09286)
- **Original effect as cited.** Baltussen, Da and Soebhag: 3.78 bp a day (t = 10.69), value-weighted quintiles, 1993-2019 — [§1](https://arxiv.org/abs/2611.09286)

### Gaps
- No cost analysis, no long-leg versus short-leg split, no ETFs; 2024, 2025 and 2026 are each insignificant alone. The original paper's numbers were not checked (SSRN unavailable).

### Inferences
- A 200-liquid-ticker universe resembles the "80 largest" group: expect about 0-1 bp with dollar-volume weights, 2-3 bp a day with equal weights or without the five largest names.
- A 2.6-3 bp long-short spread is about 1.3-1.5 bp per leg per round trip: below a 4 bp round trip and comparable only to the 0.5-2 bp round trip of mega-caps, where the effect is weakest.
- **Runnable rule.** At 15:30 each day: ROD3 = close of the 14:55 bar / previous day's 15:55-bar close - 1; rank across stocks (ETFs separately); positions proportional to (mean rank - rank), in equal-weight and 20-day dollar-volume-weight versions; hold from the 15:25-bar close to the 15:55-bar close (variant: exit at the 15:50-bar close); also bottom-minus-top quintile. Report by year and for the top 5, top 80 and remaining names by dollar volume.
- **Verdict.** Fully testable (the paper's outcome ends before the auction and needs no quotes). Expect about 2-3 bp a day long-short gross if the magnitude holds: not enough to clear costs stand-alone outside names costing under 1 bp per side.

## 2. arXiv 1005.3535 — Heston, Korajczyk & Sadka, "Intraday Patterns in the Cross-Section of Stock Returns"

### Takeaway
Same-half-hour continuation is 3.01 bp per half hour for the winner-minus-loser decile spread at a one-day lag (NYSE stocks, 2001-2005), concentrated in the first and last half hours. The authors say it loses money after the spread and present it as a way to time trades that would happen anyway. Body text read in full; the arXiv PDF omits all tables and figures, so table values are known only where the text quotes them.

### Cited Findings
- **Version and sample.** arXiv v1 (19 May 2010, "Forthcoming in the Journal of Finance"). NYSE common stocks matched to TAQ, January 2001-December 2005, 1,715 firms, 13 half-hour intervals, overnight excluded — [title page, §I.A](https://arxiv.org/abs/1005.3535)
- **Regression.** For each lag k, cross-sectional r(i,t) = a(k,t) + γ(k,t) r(i,t-k) + u(i,t), averaged over time (Fama-MacBeth); a joint version uses lags 1-65. The smallest t-statistic at the daily lags (13, 26, 39, 52, 65) is 9.62 — [§I.A, eq. 1-2](https://arxiv.org/abs/1005.3535)
- **Portfolio [G].** Equal-weighted deciles sorted on one half-hour return k lags ago; long top, short bottom, held one half hour. Lag 13: 3.01 bp (losers -1.35, winners +1.66). Two- to five-day lags: above 1 bp (t above 8.7). Positive and significant up to 40 days — [§I.A, §I.C](https://arxiv.org/abs/1005.3535)
- **Other lags.** Sorting on the mean return over lags 1-12 gives -4.67 bp; with bid, ask or midpoint returns only the lag-1 reversal stays significant, so the rest is bid-ask bounce — [§I.B-I.C](https://arxiv.org/abs/1005.3535)
- **Slots [G].** Day-1 spread: "over 11 basis points in the opening half-hour", "over eight basis points near the close", positive in every half hour 10:00-15:30 (average 1.75 bp). Five-day lag: 4.84 bp first half hour, 3.42 bp last, under 1 bp mid-day — [§I.D, §II.C](https://arxiv.org/abs/1005.3535)
- **Cross-section [G].** Excluding stocks under $5: 1.93 bp (t = 10.34). At least 10 trades per half hour: 2.45 bp (t = 18.44). Size terciles: 5.16 bp small, "one to three basis points for medium and large stocks". S&P 500 members: 2.19 bp (3.28 bp for non-members), with 9.42 bp in the last half hour against 0.98 bp mid-day — [§II.A-II.B, §IV.D, footnote 7](https://arxiv.org/abs/1005.3535)
- **Costs [N].** Buying at the offer and selling at the bid (quoted spread ≤ 10 bp), "the average results are negative for all size categories at all times of the day": about -23.78 bp per half hour for small stocks, -20 bp medium, -14 bp large; implied one-way spread cost 4-7 bp, under 5 bp for medium and large — [§II.B](https://arxiv.org/abs/1005.3535)
- **Authors' claim.** "The pattern does not present a profit opportunity in the absence of other motives to trade"; "Timing trades can reduce execution costs by the equivalent of the effective spread" — [§V, abstract](https://arxiv.org/abs/1005.3535)
- **Robustness.** Lagged volume, volatility, spread and order-imbalance changes leave the return pattern "unaffected"; 5-minute returns show "a clear daily effect at daily multiples of 78 lags" with leakage into neighbouring intervals; positive on every weekday (2.62-3.44 bp) and in every month (1.70-7.80 bp) — [§III.C, §IV.A-IV.C](https://arxiv.org/abs/1005.3535)

### Gaps
- Tables I-VIII (including the per-slot Table IV) are not in the arXiv PDF: not verified beyond the quoted text. No post-2005 evidence.

### Inferences
- The study's +0.5 bp per slot is the same order as the paper's 0.98 bp mid-day figure for S&P 500 names; untested is whether the first and last half hours still carry several bp.
- **Runnable rule.** For slot s on day d: signal = the stock's return in slot s on day d-1 (variant: mean over d-1 to d-5); long top decile, short bottom decile, equal weights, hold slot s only. Report 09:30-10:00 and 15:30-16:00 separately from the eleven mid-day slots.
- **Verdict.** Testable, largely already tested. The paper's 8-11 bp open and close spreads (4-5.5 bp per leg) would just clear 1-4 bp per leg if they held; its mid-day 1-2 bp does not. Best use: timing the entries and exits of other rules.

## 3. arXiv 2605.04004 — Mesfin, "Structural Limits of OHLCV-Based Intraday Momentum Signals in MNQ Futures" (May 2026)

### Takeaway
Single-author, unreviewed null-result study on Micro Nasdaq-100 futures: no common 5-minute OHLCV signal passes five joint gates after a 2-point round-trip cost; the opening-range long is positive net but indistinguishable from zero. Useful mainly as a protocol checklist. Main text read in full (latest revision listed 15 Sep 2026); Appendix A not read.

### Cited Findings
- **Quality.** Independent researcher; the project "began as a trading strategy search"; it corrects earlier versions' errors (t-statistics on gross returns, wrong gold-futures cost) and admits look-ahead and a 53-combination search in its two "positive control" signals — [§1, §3, §5.1, §7.1](https://arxiv.org/abs/2605.04004)
- **Data and execution.** 72,604 five-minute bars, MNQ continuous front month, 09:30-16:00 ET, December 2021-August 2025, 947 days. Signal at bar close, entry at next bar open. Cost 2.0 points round trip ($4 per micro contract), about 0.8-1.8 bp depending on index level. Expanding walk-forward: test years 2023, 2024 and January-August 2025, each trained on all earlier years from 2022 — [§2.1-2.3, §7.1](https://arxiv.org/abs/2605.04004)
- **Acceptance criteria (all five).** t ≥ 2.0 on out-of-sample net returns; ≥ 30 trades per fold; positive net return; same direction in 2023, 2024 and 2025; a permutation test (p < 0.001 in Table 3, p < 0.05 in the abstract: inconsistent) — [abstract, Table 3](https://arxiv.org/abs/2605.04004)
- **Fourteen families.** Opening-range breakout (long, short, pullback entry); Asia-session range expansion; Asia-session liquidity-grab reversal; gap-fill fade; gap continuation short; volume spike; volume dry-up; a volatility-volume-gap day classifier (reversal, continuation, close fade); event-day trend; gold-futures mean reversion — [§4](https://arxiv.org/abs/2605.04004)
- **Opening range [N].** Range = 09:30-09:55 (six bars). Long, 15-bar hold: 447 trades, gross +4.82 points, net +2.82, t = 0.88; by year +2.43, +7.04, +15.05. Long, 1-bar: -0.82 (t = -0.82). Short, 1-bar: -3.45 (t = -3.16); short, 15-bar: -2.16 (t = -0.58). Pullback entry: -4.44 (t = -1.27) — [Tables 4 and 13](https://arxiv.org/abs/2605.04004)
- **Other [N].** Volume spike, next bar: -1.92 points (t = -2.21; 2,122 trades) up, -2.45 (t = -3.08) down; volume dry-up -2.42 and -1.99. Gap-fill fade at 09:30: -1.92 (t = -0.44). Gap continuation short: +14.52 (t = 1.46) on 35 trades, -11.87 in 2024. Eleven families have gross edge of 0.07-1.50 points, below cost — [Tables 6, 7, 13](https://arxiv.org/abs/2605.04004)
- **Timing.** After range-expansion bars the move is "entirely consumed within the breakout bar"; one control signal flips from t = +4.30 to -2.78 with a one-bar delay — [§4.2, Table 12](https://arxiv.org/abs/2605.04004)

### Gaps
- No equities or ETFs; one instrument, under four years; no multiple-testing correction across families.

### Inferences
- Protocol lessons for 5-minute bars: t-statistics on net returns; entry at the next bar's open plus a one-bar-delay variant; a minimum trade count per fold; the same sign in every out-of-sample year; a fixed, disclosed count of specifications; training years excluded from stability claims.
- At index levels of 11,000-24,000, +4.82 points gross is about 2-4 bp per trade and the net about 1-2.5 bp (my conversion).
- **Runnable rule.** On QQQ and SPY (and single names): range = high and low of the 09:30-09:55 bars; at the first later 5-minute close above the high, buy at the next bar's open; exit 15 bars later or at the 15:55 close; long only.
- **Verdict.** Testable. Expect about 2-4 bp gross per trade against a 0.5-2 bp round trip in the ETFs, with t below 1 in the source: low priority.

## 4. Shorter records (cond-mat/0406696, 2112.15108, 2608.03703, 2610.39097, 2010.01727)

### Takeaway
Only the 2004 paper on reversals after extreme intraday moves yields a rule worth running (large, spread-adjusted effect, but 2000-2002 data). The machine-learning paper has no trading test and the two leveraged-ETF papers are off-topic for US intraday rules. Read selectively.

### Cited Findings
- **cond-mat/0406696, Zawadowski, Andor & Kertész (2004): data.** NYSE and NASDAQ trades and quotes, 2000-2002, one-minute series; liquid = a trade in at least 90% of trading minutes (47-252 NYSE and 101-144 NASDAQ stocks a day) — [§1, §2.4](https://arxiv.org/abs/cond-mat/0406696)
- **Event rule.** A move completed within at most 60 minutes exceeding both 4% and 8 times the stock's average 60-minute volatility at that time of day over the prior 60 days (variants: 2-6%, 6-10 times, 10-120 minutes); first 5 and last 60 minutes excluded; events at least 60 minutes apart — [§1.1, Table 1](https://arxiv.org/abs/cond-mat/0406696)
- **Effect [G], raw returns.** NYSE (222 drops, 175 rises): after drops averaging -7.6%, +0.78% in 10 minutes, +1.06% in 30, +1.02% in 60 (t = 3.69); after rises averaging +3.2%, -0.70% in 10 and -0.56% in 60 (t = 3.21). NASDAQ (215 drops, 273 rises): after drops averaging -12.2%, +0.92%, +1.69%, +1.93% (t = 5.25); after rises averaging +6.2%, -1.14%, -1.49%, -1.49% (t = 6.26). Nothing significant from 60 to 120 minutes — [Tables 1-2](https://arxiv.org/abs/cond-mat/0406696)
- **Costs [N, spread only].** Buying at the ask at minute 0 and selling at the bid 30-60 minutes later earns 2.686% (t = 4.02; 159 events after 120-minute drops) on NASDAQ, 2.149% (t = 4.17) with a two-minute entry delay; on the NYSE "the large widening of the bid-ask spread eliminates most of the profits" — [§2.4, abstract](https://arxiv.org/abs/cond-mat/0406696)
- **2112.15108, Ferreira & Medeiros (2021).** One-minute SPY and VIX, January 2005-December 2016, 09:40-15:50; each minute the previous 30 minutes forecast the next five-minute SPY return with LSTM, random forest and OLS. LSTM with VIX is "the best performing model, followed by the OLS-VIX model". Only out-of-sample R² and RMSE are reported; no trading strategy, Sharpe ratio or cost appears in the text (term search) — [§3-§5.2](https://arxiv.org/abs/2112.15108)
- **2608.03703, Zhao (Aug 2026, preliminary, AI-assisted).** Korean single-stock leveraged ETFs: tracked stocks "reverse about 75% of their first-day response to pre-open U.S. news by the next close". The US comparison is a null: "Most U.S. stocks and indices reproduce the null documented in the literature" (loop gains 0.03-0.10, MicroStrategy 0.22, against 0.51 for SK Hynix). No US rule or cost test — [abstract, §4.1, §6](https://arxiv.org/abs/2608.03703)
- **2610.39097, Murray & Sammon (Oct 2026).** Off-topic: measuring multi-day leveraged-ETF performance. Only link: "daily-reset LETFs trade in the direction of the underlying stock's return" — [abstract, §6](https://arxiv.org/abs/2610.39097)

### Gaps
- 2010.01727 was not opened (ten-document cap): not verified; the abstract-level record in overnight_intraday_decomposition.md stands.
- Not read: appendix tables of 2112.15108; most of 2608.03703 (about 150 of 4,900 lines read). The 2004 paper has no evidence after 2002.

### Inferences
- **Runnable rule (2004 reversal).** Per stock, 09:35-15:00: event if the return over the last 1-12 five-minute bars is at most -4% and at least 8 times that stock's mean absolute 60-minute return at the same time of day over the prior 60 sessions; buy at the next bar's open, sell 30 and 60 minutes later; mirror (short) after +4% moves; one event per stock per hour.
- **Verdict.** Testable. At the 2000-2002 magnitude (about 100-190 bp gross after drops, 56-149 bp after rises) it clears 1-4 bp easily, but events were rare (roughly 130-160 a year per exchange), spreads widen at events and the sample is the dot-com bust: worth one cheap run.
- **Verdict (others).** 2112.15108: not testable as specified (needs one-minute bars and the VIX index); no bp effect given. 2608.03703: predicts about zero in US names and needs leveraged-ETF asset data. 2610.39097: nothing to test.

## 5. Additional arXiv papers with results net of costs (found through arXiv's own search)

### Takeaway
arXiv's search surfaced very few on-topic papers with net-of-cost results on liquid US instruments. The three opened (an AAPL overreaction-momentum study, a 1993-2018 S&P 500 open-to-close machine-learning long-short, a Nasdaq-100 futures false-breakout test) give no clean, recent evidence of an effect that clears costs. Read selectively.

### Cited Findings
- **Search coverage.** Twenty arXiv searches (simple and advanced; finance and economics) on intraday momentum, intraday reversal, opening range, lead-lag, VWAP, volume predictability, day trading and transaction costs returned 0-24 results each; nothing on VWAP rules ("VWAP momentum": 0 results), trade-count signals or large-cap lead-lag net of costs; "opening range" returned only 2605.04004 — [arXiv advanced search](https://arxiv.org/search/advanced)
- **2602.18912, Lis, Ślepaczuk & Sakowski (Feb 2026).** Chosen as the only 2026 result testing an intraday momentum rule on a liquid US stock with explicit costs. AAPL, 1 January 2019-30 June 2022; 1-, 5-, 10- and 15-minute bars including pre- and post-market (04:00-20:00); chronological 60/20/20 split, the last 20% is the test. Overreaction = next-bar log return beyond ±(θσ + 2TC), σ = realized volatility of the last 20 bars, θ from 1.5 to 5.0; TC = 10 bp one way — [§2.1-2.2, §2.5](https://arxiv.org/abs/2602.18912)
- **Its results [N, 10 bp per side].** Rule-based overreaction ("simple momentum") benchmark: Sharpe -0.94 (194 trades) on 5-minute bars, but 1.43 with a 34.07% annual return (124 trades) on 10-minute bars (θ = 4.0, held until an opposite signal); buy-and-hold -0.13. Machine-learning models with Twitter emotion features: Sharpe 0.37-0.69 (5-minute), 0.65 (10-minute), 0.87 (15-minute) — [§3.2.2-3.2.5](https://arxiv.org/abs/2602.18912)
- **2004.10178, Ghosh, Neufeld & Sahoo (v2, June 2021).** Chosen as a cross-sectional intraday long-short on S&P 500 stocks with before- and after-cost tables. Test years 1993-2018 (26 one-year periods, each after about three years of training). Features at lags of 1-20 and 40-240 days: past open-to-close returns, close-to-close returns, and returns from past closes to today's open (today's opening price is an input). Trade: long the 10 stocks most likely to beat the median open-to-close return, short the 10 least likely, equal weights, open to close — [§3.1-3.5](https://arxiv.org/abs/2004.10178)
- **Its results.** [G] 0.64% a day (LSTM), 0.54% (random forest). [N] at "0.05% slippage cost on each half-turn" (0.2% a day): 0.444% and 0.339% a day, Sharpe 4.32 and 3.22, maximum drawdown 39% and 40%. Past open-to-close returns alone: 0.074%-0.090% a day net. The last sub-period is a "time-period of deterioration", shown only in figures — [§3.5, §4, Tables 2-3](https://arxiv.org/abs/2004.10178)
- **2610.35887, Taylor (2026).** Chosen as the only other recent US index-futures rule test deducting costs. Nasdaq-100 futures, 15-minute bars, January 2022-1 July 2026 (1,140 days); it fades a London-session false breakout of the Asia-session range, entering at 9:40 New York time. Only 6 valid trades (3 wins, 3 losses; "$3 commission plus 1.5 NQ points slippage per side"). On 484 signal days the bullish signal is right 46.9% of the time, the bearish 39.9% (p = 0.002, inverted); "no directional information beyond the daily trend regime" — [abstract, §3.1, §4.1-4.4](https://arxiv.org/abs/2610.35887)

### Gaps
- 2602.18912: the benchmark's exact entry condition and the test dates are not stated in the passages read (my arithmetic: roughly October 2021-June 2022). 2004.10178: no post-2010 numbers in the text.
- Seen but not opened (document cap): 2006.08307 (hidden-Markov intraday momentum, 2020), 1401.0462 and 1111.7103 (intraday lead-lag, 2014 and 2012), 2606.08586 (S&P 500 intraday predictability, 2026), 2603.09219 (walk-forward protocol, 2026).

### Inferences
- 2602.18912 is one stock, one test window of about eight months, the best of many settings, and the same rule loses on 5-minute bars: a hypothesis, not evidence. 34% a year over 124 trades is very roughly 20 bp net per trade (my arithmetic).
- 2004.10178 assumes fills at the same opening price it uses as an input; without auction prints the study must enter after 09:30. A 1993-2018 average says little about 2023-2026.
- **Runnable rules.** (a) Overreaction momentum: on 10-minute bars built from the 5-minute bars, σ = standard deviation of the last 20 bar returns; when a bar's return exceeds 4σ plus the round-trip cost, enter in the same direction at the next bar's open and hold until an opposite signal or the close; every ticker; the study's own costs. (b) Open-to-close long-short: fit a classifier on past open-to-close, close-to-close and overnight returns; long the top 10, short the bottom 10 from the 09:35 bar's open to the 15:55 bar's close. (c) The false-breakout rule needs overnight bars.
- **Verdict.** (a) Testable in the regular session; the claimed size would clear 1-4 bp if real, which its own 5-minute result makes doubtful. (b) Testable only as a re-fit on four years of data; today's edge is unknown and must beat 1-8 bp a day for two legs. (c) Not testable.
