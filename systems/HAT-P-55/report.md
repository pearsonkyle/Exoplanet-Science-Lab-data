# HAT-P-55

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 311408969 | 6 | 2 min | 75,025 | 2458984 to 2460506 |

## HAT-P-55 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | 29 | 2.12 | 0.12332 +0.00103 −0.00114 | 86.67 +0.25 −0.25 | 0.526 +0.029 −0.031 | 9.04 +0.18 −0.17 | 3.018 +0.023 −0.024 | 15207 +254 −279 | ok, 29 windows |

**All missions on one line:** 29 times over 4.2 yr; T0 2459667.140100 ± 0.000266, P 3.58523144 ± 1.5e-6 d; χ²ᵣ 0.9108, scatter 1.918 min (median error 2.12 min). No flag.

No period stands out in the O − C.

Period change (not significant): 248.2 ± 255 ms/yr (ΔBIC 2.419).

![O − C of HAT-P-55 b](figures/HAT-P-55_b_oc.svg)

![HAT-P-55 b folded, TESS](figures/HAT-P-55_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-55 b subtracted; 74,635 points over 1522.65 d, white noise 5288 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.41097 d | 2057 | 5.71 | 6.62 | 4 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 45, 3.6σ; another planet's transit or a gap's edge?)) |
| 66.81866 d | 3379 | 3.75 | 6.442 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 19.9219 d | 2414 | 2.3 | 5.962 | 4 | alias (single event: one transit carries 73% of the SNR²) |
| 8.182496 d | 2036 | 0.826 | 5.933 | 14 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 186, 4.4σ; another planet's transit or a gap's edge?)) |
| 21.33161 d | 2423 | 1.38 | 5.842 | 7 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 71, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

