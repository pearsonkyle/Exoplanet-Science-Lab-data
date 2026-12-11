# K2-193

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212580872 | 2 | 29 min | 6,395 | 2457217 to 2458247 |

## K2-193 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 10 | 9 | 2.72 | 0.03731 +0.00054 −0.00055 | 89.41 +0.29 −0.21 | 0.268 +0.089 −0.130 | 26.20 +0.60 −0.71 | 4.321 +0.047 −0.047 | 1392 +41 −41 | ok, 9 windows |

**All missions on one line:** 9 times over 2.8 yr; T0 2457490.437080 ± 0.001110, P 14.78775838 ± 3.9e-5 d; χ²ᵣ 2.701, scatter 4.254 min (median error 2.72 min). No flag.

Period change (not significant): 129700 ± 58000 ms/yr (ΔBIC -11.32).

![O − C of K2-193 b](figures/K2-193_b_oc.svg)

![K2-193 b folded, K2](figures/K2-193_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-193 b subtracted; 6,248 points over 1029.02 d, white noise 132.7 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 8.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.09841 d | 1936 | 7.43 | 42.26 | 2 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch -1, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 11.1σ (2553 and 1507 ppm): an eclipsing binary at 94.1968 d?) |
| 89.91335 d | 1996 | 6.31 | 41.17 | 2 | untested (single event: one transit carries 61% of the SNR²; one transit deviates (epoch -1, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 9.7σ (2503 and 1562 ppm): an eclipsing binary at 179.8267 d?) |
| 82.41574 d | 1994 | 4.89 | 39.92 | 2 | untested (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 6.0σ; another planet's transit or a gap's edge?)) |
| 96.20586 d | 1876 | 9.6 | 36.85 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 9, -6.6σ; another planet's transit or a gap's edge?)) |
| 87.45987 d | 1876 | 9.6 | 36.85 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 10, -6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 12.1σ (2635 and 1332 ppm): an eclipsing binary at 174.9197 d?; odd/even transits offset by -43.8 min (5.6σ): an eccentric eclipsing binary at 174.9197 d?) |

![Periodogram, K2](figures/residual_k2.svg)

