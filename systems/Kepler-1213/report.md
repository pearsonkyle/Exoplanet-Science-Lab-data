# Kepler-1213

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416266465 | 13 | 30 min, 10 min, 3 min, 2 min | 127,499 | 2458683 to 2460584 |
| Kepler | kplr012254909 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Kepler-1213 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 252 | folded (SNR 19) | — | 0.00848 +0.00025 −0.00026 | 89.11 +0.62 −0.86 | 0.154 +0.144 −0.107 | 9.95 +0.27 −0.40 | 4.070 +0.121 −0.084 | 72 +4 −4 | ok, 249 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 273 transits folded at one period: T0 2455689.10812 ± 0.00365, P 5.3497810 ± 0.000046 d, 68.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1213 b folded, Kepler](figures/Kepler-1213_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1213 b subtracted; 126,808 points over 1900.97 d, white noise 5017 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.7338 d | 205500 | 0.479 | 38.01 | 0 | threshold (0 transits with data) |
| 80.20302 d | 180500 | 0.401 | 37.97 | 0 |  (0 transits with data) |
| 70.87418 d | 68250 | 0.401 | 24.02 | 1 |  (1 transit with data) |
| 79.24407 d | 59390 | 0.401 | 22.74 | 1 |  (1 transit with data) |
| 97.72457 d | 31660 | 0.401 | 17.82 | 1 |  (1 transit with data; odd/even depths differ by 16.1σ (65488 and 7194 ppm): an eclipsing binary at 195.4491 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1213 b subtracted; 65,030 points over 1470.42 d, white noise 146.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.51614 d | 122.6 | 3.52 | 7.376 | 14 | threshold (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 1, 9.9σ; another planet's transit or a gap's edge?)) |
| 83.48827 d | 128.8 | 3.06 | 7.357 | 15 | threshold (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 1, 9.1σ; another planet's transit or a gap's edge?)) |
| 2.248902 d | 24.05 | 1 | 5.024 | 28 | alias |
| 0.8784268 d | 21.76 | 0.47 | 4.973 | 0 |  (0 transits with data) |
| 3.390091 d | 18.06 | 2.49 | 4.853 | 399 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

