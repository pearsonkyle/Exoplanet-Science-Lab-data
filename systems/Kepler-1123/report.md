# Kepler-1123

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27188610 | 4 | 2 min | 63,390 | 2460368 to 2460584 |
| Kepler | kplr012116380 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1123 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.61) | — | — | — | — | — | — | — | not run |
| Kepler | 309 | folded (SNR 26.8) | — | 0.01695 +0.00072 −0.00073 | 87.52 +1.16 −0.93 | 0.543 +0.124 −0.222 | 12.55 +1.44 −1.37 | 2.269 +0.075 −0.048 | 287 +25 −24 | ok, 203 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 332 transits folded at one period: T0 2455694.83335 ± 0.00189, P 4.3394702 ± 0.0000195 d, 277 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1123 b folded, Kepler](figures/Kepler-1123_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1123 b subtracted; 63,040 points over 216.64 d, white noise 21420 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.17869 d | 10220 | 1.67 | 6.025 | 3 | candidate |
| 5.340261 d | 7216 | 0.512 | 5.54 | 16 | candidate |
| 26.47142 d | 9205 | 1.25 | 5.536 | 4 | candidate |
| 6.54644 d | 6474 | 0.722 | 5.351 | 13 | alias |
| 4.560428 d | 4547 | 0.811 | 5.212 | 22 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1123 b subtracted; 64,569 points over 1459.45 d, white noise 335.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.221937 d | 181 | 0.599 | 6.716 | 0 |  (0 transits with data) |
| 6.84017 d | 107.4 | 1.06 | 5.803 | 35 | alias |
| 1.307863 d | 88.38 | 0.301 | 5.665 | 0 |  (0 transits with data) |
| 1.590251 d | 103.1 | 0.24 | 5.41 | 0 |  (0 transits with data) |
| 2.062608 d | 74.02 | 0.534 | 5.115 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

