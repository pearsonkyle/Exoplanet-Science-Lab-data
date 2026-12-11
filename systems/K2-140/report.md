# K2-140

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 380255458 | 2 | 2 min | 24,727 | 2459554 to 2460798 |

## K2-140 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 3 | 1.4 | 0.11364 +0.00166 −0.00167 | 88.85 +0.68 −0.51 | 0.293 +0.112 −0.170 | 14.59 +0.54 −0.63 | 3.700 +0.052 −0.045 | 12915 +381 −376 | ok, 3 windows |

**All missions on one line:** 3 times over 3.4 yr; T0 2460025.458997 ± 0.000552, P 6.56920506 ± 6.1e-6 d; χ²ᵣ 0.002549, scatter 0.04146 min (median error 1.4 min). No flag.

![O − C of K2-140 b](figures/K2-140_b_oc.svg)

![K2-140 b folded, TESS](figures/K2-140_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-140 b subtracted; 24,608 points over 1243.66 d, white noise 3409 ppm; periods 0.5 to 23.862 d; the periodogram's noise floor is SNR 4.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.88274 d | 1608 | 5.12 | 7.931 | 3 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 68, 4.2σ; another planet's transit or a gap's edge?)) |
| 8.953451 d | 2103 | 1.74 | 7.893 | 4 | unstable (single event: one transit carries 65% of the SNR²) |
| 11.8052 d | 1558 | 2.62 | 7.215 | 4 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 103, 3.2σ; another planet's transit or a gap's edge?)) |
| 5.97147 d | 1391 | 1.92 | 6.734 | 6 | residue (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 205, 4.4σ; another planet's transit or a gap's edge?)) |
| 4.869547 d | 1109 | 2.6 | 6.647 | 7 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 251, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

