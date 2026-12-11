# HATS-48 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 201642601 | 7 | 2 min | 109,993 | 2458654 to 2461205 |

## HATS-48 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | 50 | 2.69 | 0.10952 +0.00135 −0.00137 | 89.15 +0.43 −0.32 | 0.167 +0.063 −0.084 | 11.35 +0.07 −0.06 | 2.314 +0.016 −0.018 | 11995 +298 −298 | ok, 50 windows |

**All missions on one line:** 50 times over 7.0 yr; T0 2460197.768988 ± 0.000259, P 3.13166678 ± 7.8e-7 d; χ²ᵣ 0.7161, scatter 2.458 min (median error 2.69 min). No flag.

No period stands out in the O − C.

Period change (not significant): -87.75 ± 98.5 ms/yr (ΔBIC 3.119).

![O − C of HATS-48 A b](figures/HATS-48_A_b_oc.svg)

![HATS-48 A b folded, TESS](figures/HATS-48_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-48 A b subtracted; 109,519 points over 2550.56 d, white noise 7472 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.76. Listed: 85.78342 d (5970 ppm, SNR 8.903, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.78342 d | 5970 | 3.99 | 8.903 | 2 | candidate (single event: one transit carries 53% of the SNR²; odd/even depths differ by 3.3σ (4913 and 10703 ppm): an eclipsing binary at 171.5668 d?) |
| 67.18391 d | 7577 | 1.58 | 8.074 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 80.10321 d | 6924 | 1.58 | 7.961 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 33.59196 d | 5511 | 1.5 | 7.46 | 4 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 73, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (7791 and 2311 ppm): an eclipsing binary at 67.1839 d?) |
| 86.94177 d | 3524 | 4.76 | 7.223 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

