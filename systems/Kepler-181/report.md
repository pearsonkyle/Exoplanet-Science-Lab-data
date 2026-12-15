# Kepler-181

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27767452 | 6 | 2 min | 100,792 | 2460313 to 2460584 |
| Kepler | kplr011823054 | 19 | 29 min, 59 s | 201,200 | 2454965 to 2456424 |

## Kepler-181 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 399 | folded (SNR 27.2) | — | 0.01769 +0.00118 −0.00106 | 87.46 +1.22 −0.79 | 0.480 +0.140 −0.226 | 10.88 +0.43 −0.40 | 1.970 +0.172 −0.177 | 313 +43 −36 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 423 transits folded at one period: T0 2455694.53591 ± 0.00149, P 3.1378380 ± 0.0000111 d, 266 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-181 b folded, Kepler](figures/Kepler-181_b_kepler_fold.svg)

## Kepler-181 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 288 | folded (SNR 58.7) | — | 0.02605 +0.00089 −0.00083 | 87.22 +0.29 −0.26 | 0.650 +0.041 −0.049 | 13.40 +0.55 −0.50 | 1.948 +0.056 −0.057 | 678 +47 −43 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 309 transits folded at one period: T0 2455694.78119 ± 0.00171, P 4.3021362 ± 0.0000174 d, 635 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-181 c folded, Kepler](figures/Kepler-181_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-181 b, Kepler-181 c subtracted; 100,259 points over 271.472 d, white noise 14990 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.902973 d | 3196 | 1.46 | 6.639 | 31 | candidate |
| 95.00426 d | 12860 | 1.37 | 6.454 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 8.479699 d | 5071 | 0.744 | 5.65 | 17 | candidate |
| 16.95951 d | 6513 | 0.735 | 5.58 | 10 | alias |
| 10.98858 d | 4895 | 0.882 | 4.837 | 12 | candidate (one transit deviates (epoch 6, 3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-181 b, Kepler-181 c subtracted; 200,517 points over 1459.46 d, white noise 327.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.19689 d | 342.9 | 1.23 | 6.397 | 12 | candidate |
| 44.71354 d | 237.1 | 1.66 | 6.367 | 29 | alias |
| 1.090773 d | 78.53 | 0.321 | 5.906 | 91 | alias |
| 17.83348 d | 156.9 | 1.27 | 5.703 | 41 | alias (one transit deviates (epoch 53, 5.1σ; another planet's transit or a gap's edge?)) |
| 2.273878 d | 115 | 0.278 | 5.537 | 43 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

