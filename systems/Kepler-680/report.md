# Kepler-680

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26473621 | 5 | 2 min | 81,580 | 2460368 to 2460584 |
| Kepler | kplr012110942 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-680 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.01) | — | — | — | — | — | — | — | not run |
| Kepler | 362 | folded (SNR 31.5) | — | 0.01939 +0.00068 −0.00067 | 85.97 +0.83 −0.73 | 0.599 +0.073 −0.095 | 8.51 +0.59 −0.50 | 2.719 +0.133 −0.076 | 376 +27 −26 | ok, 335 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 392 transits folded at one period: T0 2455693.38077 ± 0.00222, P 3.6899071 ± 0.0000195 d, 365 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-680 b folded, Kepler](figures/Kepler-680_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-680 b subtracted; 81,143 points over 216.64 d, white noise 34680 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.80973 d | 10530 | 1.68 | 5.343 | 7 | candidate |
| 6.936576 d | 6895 | 1.25 | 5.029 | 20 | candidate |
| 2.728516 d | 3416 | 2.15 | 4.818 | 40 | candidate |
| 3.071779 d | 6008 | 0.798 | 4.729 | 37 | candidate |
| 0.5121514 d | 1908 | 1.26 | 4.704 | 225 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-680 b subtracted; 64,595 points over 1459.45 d, white noise 444.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6090191 d | 72.14 | 0.338 | 5.635 | 0 |  (0 transits with data) |
| 12.92727 d | 175.5 | 1.26 | 5.628 | 50 | candidate |
| 0.9973565 d | 71.53 | 0.495 | 5.276 | 0 |  (0 transits with data) |
| 0.9794982 d | 53.97 | 0.658 | 4.625 | 0 |  (0 transits with data) |
| 0.8004307 d | 57.29 | 0.461 | 4.569 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

