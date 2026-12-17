# Kepler-213

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159521326 | 9 | 30 min, 10 min, 2 min | 86,011 | 2458711 to 2460559 |
| Kepler | kplr008557374 | 22 | 29 min, 59 s | 573,518 | 2454965 to 2456391 |

## Kepler-213 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |
| Kepler | 451 | folded (SNR 36.3) | — | 0.01221 +0.00053 −0.00053 | 84.73 +0.58 −0.51 | 0.680 +0.040 −0.057 | 7.38 +0.27 −0.28 | 1.921 +0.099 −0.058 | 149 +13 −13 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 488 transits folded at one period: T0 2455677.06068 ± 0.00153, P 2.4623422 ± 0.00000918 d, 160 ppm in the fold.

Kepler fit: 74 of 147 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-213 b folded, Kepler](figures/Kepler-213_b_kepler_fold.svg)

## Kepler-213 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 215 | folded (SNR 34.4) | — | 0.02167 +0.00158 −0.00131 | 85.22 +0.17 −0.17 | 0.963 +0.004 −0.004 | 11.55 +0.37 −0.36 | 1.096 +0.037 −0.035 | 469 +71 −55 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 252 transits folded at one period: T0 2455676.41239 ± 0.00077, P 4.8229865 ± 0.00000902 d, 290 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-213 c folded, Kepler](figures/Kepler-213_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-213 b, Kepler-213 c subtracted; 85,538 points over 1847.82 d, white noise 5182 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.99617 d | 5701 | 2.06 | 7.592 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 87.18906 d | 4623 | 3.43 | 7.489 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 71.67944 d | 4528 | 2.25 | 7.485 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 63.63308 d | 4105 | 2.91 | 7.484 | 4 | candidate (single event: one transit carries 73% of the SNR²) |
| 81.13804 d | 5127 | 2.91 | 7.48 | 2 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-213 b, Kepler-213 c subtracted; 571,866 points over 1426.42 d, white noise 160.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.95764 d | 96.73 | 0.961 | 5.777 | 18 | candidate |
| 7.259443 d | 47.32 | 1.12 | 5.155 | 81 | alias |
| 2.960359 d | 31.62 | 0.901 | 4.832 | 123 | alias (one transit deviates (epoch 405, -3.1σ; another planet's transit or a gap's edge?)) |
| 58.9033 d | 81.21 | 2.44 | 4.789 | 22 | alias |
| 71.23952 d | 95.02 | 2.2 | 4.507 | 16 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

