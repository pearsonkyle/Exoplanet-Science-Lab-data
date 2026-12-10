# HAT-P-1

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 346338552 | 4 | 30 min, 2 min | 54,778 | 2458739 to 2460610 |

## HAT-P-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 22 | 0.99 | 0.11533 +0.00053 −0.00054 | 85.86 +0.12 −0.11 | 0.732 +0.010 −0.011 | 10.14 +0.15 −0.13 | 2.843 +0.015 −0.015 | 13300 +124 −124 | ok, 22 windows |

**All missions on one line:** 22 times over 5.1 yr; T0 2460057.205365 ± 0.000140, P 4.46529951 ± 9.7e-7 d; χ²ᵣ 1.016, scatter 1.002 min (median error 0.99 min). No flag.

No period stands out in the O − C.

Period change (not significant): -135.3 ± 107 ms/yr (ΔBIC 1.464).

![O − C of HAT-P-1 b](figures/HAT-P-1_b_oc.svg)

![HAT-P-1 b folded, TESS](figures/HAT-P-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-1 b subtracted; 54,519 points over 1871.62 d, white noise 1752 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 9.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.77826 d | 5088 | 5.31 | 32.18 | 2 | untested (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -15.1σ; another planet's transit or a gap's edge?)) |
| 65.72267 d | 5088 | 5.31 | 32.18 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -15.1σ; another planet's transit or a gap's edge?)) |
| 51.11763 d | 5088 | 5.31 | 32.18 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -15.1σ; another planet's transit or a gap's edge?)) |
| 48.42723 d | 5088 | 5.31 | 32.18 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -15.1σ; another planet's transit or a gap's edge?)) |
| 55.76469 d | 5076 | 5.31 | 32.15 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.5σ; odd/even depths differ by 20.9σ (8033 and 1309 ppm): an eclipsing binary at 111.5294 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

