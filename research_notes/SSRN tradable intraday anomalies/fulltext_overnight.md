# Full-text verification: overnight (close-to-open) premium papers

Read on 14 December 2026 from downloaded full text (figures are images and were not readable): Liberty Street post (entire); Staff Report 917 (introduction; sections II, III.A, III.C, III.E, IV.A, V; Tables III, IV, V, IX; appendix A.1); Lou-Polk-Skouras JFE 2019 (sections 1, 3, 4.1, 4.2.1, 4.5.2) and its internet appendix (text, captions); clientele paper, May 2026 version (sections 1, 3, 4.1, 4.4, 5.1; Tables VI-VIII), with the July 2024 version checked for differences; arXiv 2507.04481 (sections 1, 2, 4.1, 5.2-5.4, 6; Tables 1, 3, 4, 8, 9). Returns are gross of costs unless marked net. "bp" = basis points.

## 1. What exactly does the New York Fed's 2026 "The Disappearing Overnight Drift" report?

### Takeaway
It is a blog post, not a paper. In S&P 500 E-mini futures the 2:00-3:00 a.m. ET hour that paid about 3.7% a year in 1998-2020 is "flat" over January 2021-December 2025, which the authors attribute to a halving of closing order-imbalance dispersion. It gives no figure for the full close-to-open return after 2021 and no single-stock or cash-ETF evidence.

### Cited Findings
- Post dated July 1, 2026, by Boyarchenko, Larsen and Whelan. It links only to their 2021 post and the 2023 RFS article and refers to unlinked "ongoing work". — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Instrument and windows: S&P 500 E-mini futures; average annualized hourly log returns over the CME day (18:00-18:00 ET); samples 1998-2020 (5,691 trading days) and January 2021-December 2025 (1,245 trading days). — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Magnitude: the 2:00-3:00 window "previously generated roughly 3.7 percent per annum" and "has averaged close to zero since 2021"; it was "previously responsible for more than 60 percent of the contract's 5.9 percent annualized close-to-close return" and "is flat" in 2021-25. No post-2021 estimate, t-statistic or cost adjustment is given. — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Other contracts: "The same pattern holds in the E-mini Nasdaq-100 (NQ) and E-mini Dow Jones (YM) contracts" (one sentence, no numbers). — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Driver 1: relative signed volume (RSV), the net buyer-initiated share of volume in 15:15-16:15 ET, bounded in [-1, +1]. Its standard deviation "fell from 6.5 percent to 2.9 percent" between the samples; the rolling 252-day series (1999-2025) "trended downward over most of the original sample". — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Predictive link: days sorted into four bins of end-of-day signed volume. In 2007-20 large negative closing imbalances are followed by positive overnight returns and large positive ones by flat or negative returns; in 2021-25 "the spread is much narrower". Chart only. — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Driver 2: VIX mean 20.4 -> 19.4 (medians 18.6 -> 18.2). Driver 3 is proxied by overnight liquidity only: the overnight share of E-mini volume rose from 15% to 16%. — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Conclusion: the decomposition "attributes the bulk of the decline" to imbalance dispersion; prediction: "if order-imbalance dispersion widens back toward its pre-2020 range, the overnight drift should reappear in the same 2:00-3:00 window". — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Only cash-market reference: NightShares' NSPY and NIWM (launched June 2022; long index futures at the US close, sold at the US open) "were closed fourteen months later, consistent with the weakened pattern over this sample (though ETF-specific costs likely also contributed)". — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)

### Inferences
- The three drivers are compared through sample means and charts; nothing is formally tested. Using the hour's 2.65% annual volatility from Staff Report 917, 1,245 days imply a standard error near 0.5 bp per day, so a zero mean sits about three standard errors below the earlier 1.48 bp.
- The post documents the loss of one futures hour and of the imbalance-conditioned spread. It does not show that the 16:00-to-09:30 return fell, so it weakens one mechanism behind the study's result without contradicting the result.
- Post-2020 evidence across everything read: the futures hour is gone in 2021-25; its best year was 2020 (section 2), so the break is abrupt, not a fade; S&P 500 stocks still earned about 4 bp per night in 2011-2022 (section 4); no full text reports single-stock or ETF close-to-open returns for 2023-2026.

### Gaps
- Post-2021 close-to-open returns for ES, NQ or YM are not reported (the second chart plots all 24 hours, but only as an image).
- No staff report or working paper for the 2026 results is linked.

## 2. What does the original "The Overnight Drift" (Staff Report 917) specify?

### Takeaway
On E-mini mid-quotes for 1998-2020 the drift is 1.48 bp per day in 2:00-3:00 a.m. ET. The futures close-to-open leg earned 4.6% a year gross but 0.4% after paying the bid-ask spread; the only rule that survives costs is conditional: hold 1:30-3:30 a.m. only after a negative last-hour order imbalance (net Sharpe 1.10).

### Cited Findings
- Version and data: Staff Report 917, February 2020, revised August 2022. Most liquid S&P 500 E-mini contract; returns from mid-quotes of the best bid and offer; trades signed against prevailing quotes; January 5, 1998-December 31, 2020. (Sections I-II.) — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- Headline: 2:00-3:00 returns average "3.7% on an annualized basis (1.48 basis points per day)"; hours 24-01, 01-02, 02-03 earn 0.46, 0.43, 1.5 bp (t = 2.8, 2.8, 7.1). Close-to-close log return 5.9% a year; "from 16:15 to 9:30 equity returns averaged 3.6% p.a." (Sections II.A-B, pp. 8-9.) — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- After the open: the 9:00-10:00 return is -1.2 bp (t 2.6) and returns "remain persistently negative until 12:00". In the split sample this opening-hour return is large and negative in 1998-2010 but "slightly positive and insignificant" in 2011-2020; the drift is "large, positive, and significant at the 5%" in both halves. (Sections II.A-C.) — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- Year by year: positive in 20 of 23 years, significant at 10% in 17; slightly negative in 2002, 2008 and 2019; "the largest yearly average OD return (10.7% p.a.) occurred in 2020". (Section II.C.) — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- Imbalance measure: RSV = (buys - sells) / (buys + sells). Closing RSV over 15:15-16:15 has mean 0.24% and standard deviation 6.55%; the 16:00-16:15 quarter has the largest mean (0.96%, t 7.04). (Table III panel c.) — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- Regressions of hourly overnight returns (bp) on the previous closing RSV: slope -17.46 (t = -8.14, adjusted R2 0.57%) for 2:00-3:00; -17.96 (t = -6.01) for 3:00-4:00; -6.81 (t = -4.16) for 20:00-21:00. "A 1-standard deviation (6.55%) decrease in RSV close (a sell-off) induces a ... 1.15 basis point increase in returns between 2:00-3:00." Imbalances measured before 14:15 are insignificant. (Section IV.A, Table V.) — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- Asymmetry (Table IV; drift by terciles of closing RSV and closing VIX, low / medium / high VIX). After negative-RSV closes: 0.88 / 4.93 / 12.66 (smallest imbalance), 3.23 / 6.33 / 13.03 (medium), 4.42 / 8.93 / 7.01 (largest). After positive-RSV closes: 0.59 / 0.80 / 2.33, -2.41 / 1.96 / 6.02, -0.12 / -0.11 / -1.96, which the text calls "no clear pattern". Conditional on a sell-off the overnight return in volume time is about 17% a year (section III.C). — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- Strategies, 2004.1-2020.12 (Table IX; annualized %; gross from mid-quotes, net buying at the ask and selling at the bid):

| Strategy | Gross mean | Gross Sharpe | Net mean | Net Sharpe |
|---|---|---|---|---|
| Close-to-close (hold) | 8.95 | 0.42 | 8.95 | 0.42 |
| Close-to-open (from 16:15) | 4.62 | 0.34 | 0.38 | -0.04 |
| Open-to-close (9:30-16:15) | 4.20 | 0.23 | -0.05 | -0.06 |
| Drift, 2:00-3:00 | 3.75 | 1.10 | -0.59 | -0.54 |
| Drift+, 1:30-3:30 | 6.21 | 1.30 | 1.91 | 0.26 |
| Drift+ only after closing RSV < 0 | 6.07 | 1.78 | 4.04 | 1.10 |

  — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- The conditional rule is invested on about 50% of days and turns $1 (January 2004) into $1.9 by December 2020 net. "With transaction costs, the OD is not profitable in practice." Strategies start in 2004 because the overnight spread reached one tick then. (Section V, pp. 27-29.) — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)

### Inferences
- Net minus gross on the futures close-to-open leg is 4.24% a year, about 1.7 bp per night: one one-tick round trip. A penny spread on a several-hundred-dollar ETF is a smaller fraction than a futures tick was in 2004-2020, so this cost result does not transfer one for one to the study's 0.5 bp ETF round trip (my assessment).

### Gaps
- Close-to-open exit time: 9:30 in the text, 8:30 in the Table IX caption. Table IV does not restate units; cell values average to the 3.7% unconditional mean, so I read them as % a year.
- Online-appendix sub-sample tables not read.

## 3. What do Lou, Polk & Skouras report in full ("A Tug of War"), and what does the clientele paper add?

### Takeaway
The 3.47% a month overnight hedge return uses an "open" equal to the 9:30-10:00 volume-weighted price; with the midquote at the open it is 1.88%. The sample is 1993-2013, monthly deciles, gross. The clientele paper (data to 2023) is a quarterly market-timing result on ten-year-smoothed SPY returns and offers no daily rule and no post-2020 split.

### Cited Findings
- Sample: CRSP-Compustat US stocks, 1993-2013; excludes prices below $5 and the bottom NYSE size quintile; value-weighted portfolios, NYSE breakpoints. (Section 3, pp. 195-197.) — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Open price: "the volume-weighted average price (VWAP) in the first half hour of trading (9:30 am-10:00 am) as reported in TAQ"; observations with fewer than 1,000 shares in that half hour are dropped; the window holds 14.25% of daily dollar volume. Intraday return = close / open - 1; the overnight return is imputed from the close-to-close return. Footnote 8 lists robustness to the CRSP open, the first TAQ trade and the midquote at the open. — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Table 1 Panel A (sort on lagged one-month overnight return; decile 10 minus 1, next month): overnight +3.47% a month excess (t = 16.57), 3.47% three-factor (t = 16.83); intraday -3.24% excess (t = -9.34), -3.02% three-factor (t = -9.74). — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Sort on lagged one-month intraday return: intraday +2.19% a month (t = 6.72); overnight -1.81% (t = -8.44). (Section 4.1.) — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Midquote open (untabulated): past-overnight sort gives overnight three-factor alpha 1.88% (t = 8.75) and intraday -1.43% (t = -7.05); past-intraday sort gives intraday 1.35% (t = 4.86) and overnight -0.85% (t = -3.31). (pp. 197-198.) — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Persistence: all four strategies stay significant "up to five years later" (Figure 2). — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Market and large caps: the value-weight market earns 0.38% a month intraday and 0.55% overnight; for the top 1% of NYSE stocks "essentially all of their risk premium is earned overnight". (Section 4.2.1.) — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Costs: "transaction costs will make the actual profitability of a trading strategy exploiting these overnight/intraday patterns much less attractive" (p. 193); no estimate. — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- Internet appendix (February 2018): its early/late and large-cap splits (Table A10) cover momentum only, not the past-overnight sort. — [Appendix PDF](https://personal.lse.ac.uk/loud/ATugofWar_appendix.pdf)
- Clientele paper, May 2026 version: SPY, 1993-2023; open = 9:30-10:00 VWAP; signal = exponentially weighted average of monthly log overnight (intraday) returns with weight 1/121 (half-life about seven years). Average quarterly overnight return 1.84% against 0.21% intraday. (Sections 3.1-3.4.) — [Clientele 2026](https://personal.lse.ac.uk/POLK/research/LPS_ClientelePerspectiveOnEquityPremium_20260603.pdf)
- Results per one standard deviation, quarterly, 1997Q1-2023Q4: smoothed overnight returns forecast the close-to-close excess return with t = -5.44 (R2 15.5%; 3.36% a quarter); the intraday return with -1.85% (t = -3.98); smoothed intraday returns forecast the overnight return with +1.42% (t = 2.82). The authors "emphasize that these regressions are not meant to be interpreted as potential trading strategies". (Section 4.1, Table VIII.) — [Clientele 2026](https://personal.lse.ac.uk/POLK/research/LPS_ClientelePerspectiveOnEquityPremium_20260603.pdf)
- Sub-samples (Table VI): t = -4.80 (R2 15.3%) for 1997Q1-2010Q2 and t = -2.09 (R2 10.4%) for 2010Q3-2023Q4. Out-of-sample 2000-2023 (Table VII): Sharpe 0.51, 0.66, 0.70 for three timing rules against 0.39 for buy-and-hold; turnover 24-57% a quarter, "break-even transaction costs of 4-13%". A dummy for 2020Q2-Q4 adds 9-13% a quarter to overnight returns. — [Clientele 2026](https://personal.lse.ac.uk/POLK/research/LPS_ClientelePerspectiveOnEquityPremium_20260603.pdf)
- The July 2024 version has the same sample end (2023) and the same 0.5-0.7 Sharpe range. — [Clientele 2024](https://personal.lse.ac.uk/loud/LouPolkSkouras.pdf)

### Inferences
- A 9:30-10:00 VWAP open puts the first half hour of trading into the "overnight" return. The study's first-print open is closest to the midquote variant, so 1.88% a month is the relevant benchmark.
- "Night extends the day" must not be turned into a daily rule: at monthly and daily horizons the cross-section shows the opposite sign (intraday losers earn more the next night; sections 3 and 4).
- The clientele signal cannot be built from four years of bars.

### Gaps
- No post-2013 firm-level results and no post-2015 or post-2020 split of the overnight premium in either paper.

## 4. What do arXiv papers on overnight returns add?

### Takeaway
Glasserman et al. (arXiv 2507.04481) show S&P 500 stocks still earning about 4 bp per night in 2011-2022, and contain a bars-computable benchmark: the day's worst intraday performers earn 5-6 bp the next night against about 3 bp for the rest. The Cartea-Cucuringu-Jin-Wilson paper is not on arXiv.

### Cited Findings
- Universe and prices: S&P 500 constituents (887 firms), CRSP daily open and close; overnight = close to next open, including dividends; news 1996-December 2022. Equal-weighted overnight minus intraday return since 2000: "2.75 basis points per day, or roughly 7.2% per year". (Sections 1-2.) — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481)
- Annual firm-level correlations, 2000-2021 (Table 1): intraday->intraday 0.19, overnight->overnight 0.29, intraday->overnight -0.27, overnight->intraday -0.26. — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481)
- News signal: yearly forecast from four years of topic exposures; the 25 highest overnight forecasts are held only overnight. Equal-weighted bp per day (standard errors): 2001-2022 selected 11.0 (1.4), other stocks 3.4 (1.0) overnight and 2.0 (1.5) intraday; 2011-2022 fully out-of-sample selected 6.9 (1.7), others 4.0 (1.4) overnight and 2.0 (1.6) intraday. (Tables 3-4.) — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481)
- Benchmark rule (equation 18, Table 8): each day take the m stocks with the lowest intraday return; their next close-to-open return, characteristics-adjusted, is 5.2 (2.1), 6.1 (1.8), 6.1 (1.6) bp for m = 25, 50, 75, against 3.2, 3.0, 2.8 (1.4) for remaining stocks. — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481)
- Mirror (Table 9): the m stocks with the highest overnight return earn -9.6 (2.3), -6.2 (2.0), -4.3 (1.9) bp intraday that day; other stocks +1.1 to +1.5 (1.6). — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481)
- Costs: "Because of the extreme turnover required to trade the over-intra effect, our findings fall short of being a viable trading strategy." — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481)
- arXiv's search returns no result for "Cartea overnight" and nothing relevant for "volume shocks overnight returns". — [arXiv search](https://arxiv.org/search/?query=Cartea+overnight&searchtype=all)
- Abstract only: a May 2026 paper on Micro E-mini Nasdaq futures (947 days of 5-minute data, 2021-2025) flags 40 days with a large overnight gap, large first-30-minute return and high first-bar volume; 77.6% reverse from their intraday peak; "Eight directional configurations were tested. None passed" (best T = 1.46). — [arXiv 2605.11423](https://arxiv.org/abs/2605.11423)

### Inferences
- Tables 8-9 do not state their sample; their 1,313,830 observations are exactly half of Table 7's stacked 2011-2022 count, so I read them as 2011-2022.
- Published unconditional overnight averages are 1.4-1.8 bp (ES), about 2.9 bp (SPY, 1.84% a quarter) and 3.4-4.0 bp (S&P 500 stocks outside the 25 news picks, equal-weight). The study's +6 bp net exceeds all of them, which fits a high-beta, bull-market sample better than a stable premium.

### Gaps
- The volume-shock signal of Cartea et al. remains unverified. No arXiv full text covers US close-to-open returns after 2022. Size splits in 2507.04481 were not found; the whole universe is large-cap.

## 5. Which conditional variants have the strongest documented support and are computable from regular-session 5-minute bars?

### Takeaway
Three rules qualify: buy the day's intraday losers (daily, exact from bars, sample to 2022), hold only after last-hour net selling (largest net effect, but needs a proxy and weakened after 2021), and past-month overnight winners (strongest statistics, oldest sample).

### Cited Findings

| # | Rule as documented | Effect and location | Bars-only version for the 20 names |
|---|---|---|---|
| 1 | Each day, the m lowest open-to-close returns in the S&P 500 (m = 25/50/75); buy at the close, sell at the next open | 5.2-6.1 bp per night against 2.8-3.2 for others; Table 8 — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481) | Exact: rank the 20 names on 09:30-to-15:55 return; hold the bottom 2-3 |
| 2 | Closing RSV over 15:15-16:15 negative -> long ES 1:30-3:30 a.m.; otherwise flat | Gross 6.07% a year, Sharpe 1.78; net 4.04%, Sharpe 1.10; 2004-2020; Table IX — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf) | Proxy: signed volume over gross volume of the 15:00-15:55 bars (bar signed by close minus open or close minus bar VWAP), on SPY/QQQ or per name; hold 15:55 to open |
| 3 | Rule 2 plus closing VIX in its top tercile | 12.66-13.03% a year against 0.88-3.23% in the low-VIX tercile (small and medium imbalances); Table IV — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf) | Replace VIX with trailing realized volatility of SPY 5-minute returns |
| 4 | Month-end sort on past one-month overnight return; hold the top decile overnight next month | Decile spread +3.47% a month (t 16.57); 1.88% with midquote open; 1993-2013; Table 1 — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf) | Exact: 21-day sum of close-to-open returns; top 5 against bottom 5 |
| 5 | Exit at the open: highest overnight returns reverse intraday | -9.6 to -4.3 bp the same day; Table 9 — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481) | Exact; a check on the exit, not an entry signal |

### Inferences
- Rules 1 and 2 are the same reversal seen at daily and last-hour horizons (the monthly version is in section 3), so they should be tested jointly, not as independent discoveries.
- Rule 2 carries the only documented post-2021 warning (section 1), and bars end at 16:00 while the futures window runs to 16:15.
- With 20 names, cross-sectional sorts have little breadth; time-series versions (a name against its own history) may be more informative.

### Gaps
- No document tests any of these rules net of costs in cash equities, or after 2022.

## 6. What in these full texts contradicts or weakens overnight_intraday_decomposition.md?

### Takeaway
No headline number was wrong, but several were mis-scoped: the "almost 100%" share, the three-contract sample, the Lou-Polk-Skouras open price, the "night extends the day" horizon and the "not testable" verdict on Glasserman et al.

### Cited Findings
- P8: "almost 100% of the U.S. equity premium" in one hour comes from the earlier abstract. The August 2022 revision reports 3.7% out of 5.9% a year, and the 2026 post says "more than 60 percent". — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- Table row "ES, NQ, YM futures, 2021-2025 (1,245 days)": the day count, charts and numbers are for ES only. — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Section 4: the VIX and overnight-volume figures, previously taken from a secondary summary, are confirmed. "The authors test three candidates" overstates it: they compare means, and risk-bearing capacity is proxied only by overnight volume share. — [Liberty Street 2026](https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/)
- Section 3 gap ("no explicit per-trade cost model"): SR 917 has one for futures; crossing the spread cuts the close-to-open leg from 4.62% to 0.38% a year. — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)
- P4: the two sets of numbers (t 16.57 with -3.24%; t 16.83 with -3.02%) are excess returns and three-factor alphas from the same Table 1, not different versions. Sample 1993-2013 and the half-hour VWAP open are confirmed; the missing caveat is the midquote result (1.88% and -1.43%). The cost quotation is verbatim (p. 193). — [JFE PDF](https://personal.lse.ac.uk/polk/research/TugOfWar.pdf)
- P5: "night extends the day" is a quarterly, ten-year-smoothed market regression that the authors say is not a trading strategy; "Sharpe about 0.7" is the top of a 0.51-0.70 range; data end in 2023. — [Clientele 2026](https://personal.lse.ac.uk/POLK/research/LPS_ClientelePerspectiveOnEquityPremium_20260603.pdf)
- P17: "Testable — no" is too strong. The news signal is not computable, but the intraday-loser benchmark and the unconditional averages are; return tests cover 2001-2022. — [arXiv 2507.04481](https://arxiv.org/abs/2507.04481)
- Proxy table, dealer-inventory row: use the last hour only, since imbalances before 14:15 are insignificant. — [SR 917](https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr917.pdf)

### Inferences
- Variant 5 in the notes (hold after "down days") should be re-specified: the documented triggers are last-hour signed volume and a name's own intraday return, not the day's market return.

### Gaps
- Still unverified: Cartea et al., Haghani et al., and every SSRN-only paper in the notes (SSRN and NBER were not readable in this session).
- "Eight of the nine countries" (notes, section 1 gaps): not found by text search in the JFE article or its appendix; Table A8 not read.
