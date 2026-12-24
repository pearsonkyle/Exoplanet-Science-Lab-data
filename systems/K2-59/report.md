# K2-59

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188570847 | 2 | 2 min | 25,694 | 2459448 to 2460829 |
| K2 | ktwo206027655 | 1 | 29 min | 3,047 | 2456977 to 2457046 |

## K2-59 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 6.34 | 0.03259 +0.00185 −0.00187 | 88.95 +0.22 −0.21 | 0.745 +0.064 −0.094 | 40.50 +4.67 −3.87 | 2.798 +0.163 −0.156 | 1062 +124 −118 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457007.752194 ± 0.002710, P 20.69440503 ± 3.4e-3 d; χ²ᵣ 0.8007, scatter 3.476 min (median error 6.34 min). No flag.

![O − C of K2-59 b](figures/K2-59_b_oc.svg)

![K2-59 b folded, K2](figures/K2-59_b_k2_fold.svg)

## K2-59 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 6 | 5.24 | 0.03355 +0.00174 −0.00169 | 88.24 +0.30 −0.27 | 0.830 +0.043 −0.054 | 26.95 +3.32 −2.38 | 1.964 +0.109 −0.099 | 1126 +120 −111 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2457009.299549 ± 0.001580, P 11.29674125 ± 8.7e-4 d; χ²ᵣ 0.6505, scatter 4.483 min (median error 5.24 min). No flag.

![O − C of K2-59 c](figures/K2-59_c_oc.svg)

![K2-59 c folded, K2](figures/K2-59_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-59 b, K2-59 c subtracted; 25,576 points over 1380.83 d, white noise 8003 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.783468 d | 4551 | 0.4 | 6.277 | 13 | candidate |
| 1.623688 d | 3104 | 0.462 | 6.073 | 23 | candidate |
| 0.8115561 d | 1980 | 0.493 | 5.553 | 44 | candidate |
| 0.9970478 d | 1541 | 0.929 | 5.462 | 38 | candidate |
| 2.752638 d | 3381 | 0.551 | 5.437 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-59 b, K2-59 c subtracted; 2,973 points over 69.0797 d, white noise 193.7 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.0786 d | 2009 | 1.08 | 15.58 | 1 | threshold (1 transit with data) |
| 8.560068 d | 888.4 | 1.38 | 14.89 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, 15.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.1σ; odd/even depths differ by 12.8σ (49 and 1539 ppm): an eclipsing binary at 17.1201 d?) |
| 0.8787475 d | 93.75 | 1.23 | 4.611 | 27 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 23.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.1σ (12 and 180 ppm): an eclipsing binary at 1.7575 d?) |
| 0.8380452 d | 115.7 | 0.689 | 4.462 | 0 |  (0 transits with data) |
| 1.042185 d | 118.4 | 0.88 | 4.43 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
