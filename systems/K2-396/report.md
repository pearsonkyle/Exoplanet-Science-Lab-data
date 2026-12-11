# K2-396

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 59088823 | 3 | 2 min | 46,920 | 2459474 to 2460259 |
| K2 | ktwo246953392 | 1 | 29 min | 3,496 | 2457821 to 2457901 |

## K2-396 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 97 | not recovered (fold SNR 3.81) | — | — | — | — | — | — | — | not run |
| K2 | 112 | folded (SNR 30.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.81; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 119 transits folded at one period: T0 2457860.72458 ± 0.00113, P 0.6738620 ± 0.0000329 d, 336 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-396 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | folded (SNR 8.69) | — | 0.05665 +0.00328 −0.00363 | 89.39 +0.41 −0.42 | 0.434 +0.206 −0.279 | 40.85 +3.66 −5.64 | 4.644 +0.252 −0.217 | 3209 +383 −398 | ok, 3 windows |
| K2 | 3 | 3 | 2.75 | 0.03127 +0.00124 −0.00088 | 89.38 +0.39 −0.42 | 0.439 +0.194 −0.260 | 40.82 +3.47 −5.64 | 4.511 +0.109 −0.092 | 978 +79 −55 | ok, 3 windows |

TESS: too shallow to time transit by transit; all 5 transits folded at one period: T0 2459864.52440 ± 0.00456, P 25.7615808 ± 0.000519 d, 2940 ppm in the fold.

**All missions on one line:** 3 times over 0.1 yr; T0 2457855.176041 ± 0.001240, P 25.76514113 ± 1.7e-3 d; χ²ᵣ 0.2182, scatter 0.9187 min (median error 2.75 min). No flag.

![O − C of K2-396 c](figures/K2-396_c_oc.svg)

![K2-396 c folded, TESS](figures/K2-396_c_tess_fold.svg)

![K2-396 c folded, K2](figures/K2-396_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-396 b, K2-396 c subtracted; 46,763 points over 785.179 d, white noise 5412 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.50154 d | 3368 | 4.34 | 8.413 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 38.92243 d | 3368 | 4.34 | 8.411 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 46.22161 d | 3509 | 3.99 | 8.376 | 2 | untested (single event: one transit carries 70% of the SNR²) |
| 41.08587 d | 3509 | 3.99 | 8.376 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 18.04765 d | 3196 | 1.61 | 7.144 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-396 b, K2-396 c subtracted; 3,418 points over 80.4808 d, white noise 134.8 ppm; periods 0.5 to 40.24 d; the periodogram's noise floor is SNR 5.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.16343 d | 1499 | 1.32 | 22.65 | 2 | residue (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 1, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 3.6σ (1224 and 1706 ppm): an eclipsing binary at 48.3269 d?) |
| 28.77414 d | 2171 | 1.81 | 21.42 | 1 |  (1 transit with data) |
| 29.435 d | 2181 | 1.83 | 21.4 | 1 |  (1 transit with data) |
| 27.58899 d | 2183 | 2.49 | 21.18 | 1 | residue (1 transit with data) |
| 23.54424 d | 1392 | 1.44 | 21.08 | 2 | unstable (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 1, -10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.6σ) |

![Periodogram, K2](figures/residual_k2.svg)

