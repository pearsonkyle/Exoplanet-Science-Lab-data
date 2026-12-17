# Kepler-594

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299087968 | 3 | 2 min | 46,523 | 2460480 to 2460559 |
| Kepler | kplr011656721 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-594 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 98 | folded (SNR 36.9) | — | 0.02293 +0.00053 −0.00052 | 88.71 +0.19 −0.17 | 0.566 +0.054 −0.062 | 25.20 +1.09 −1.00 | 3.519 +0.067 −0.062 | 526 +25 −24 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455695.65946 ± 0.00286, P 13.6461790 ± 0.0000925 d, 508 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-594 b folded, Kepler](figures/Kepler-594_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-594 b subtracted; 46,265 points over 79.3182 d, white noise 15600 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.29873 d | 9351 | 0.89 | 5.682 | 5 | residue |
| 3.9821 d | 3624 | 1.31 | 5.049 | 18 | candidate |
| 4.677089 d | 6246 | 0.673 | 5.045 | 12 | candidate |
| 3.096009 d | 5173 | 0.535 | 5.012 | 22 | candidate |
| 6.797809 d | 6815 | 0.772 | 5.004 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-594 b subtracted; 64,561 points over 1459.45 d, white noise 313.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5845565 d | 93.66 | 0.111 | 6.059 | 0 |  (0 transits with data) |
| 1.883836 d | 102 | 0.277 | 5.731 | 0 |  (0 transits with data) |
| 5.583675 d | 117.9 | 0.565 | 5.476 | 0 |  (0 transits with data) |
| 3.856955 d | 63.6 | 1.26 | 5.372 | 207 | candidate |
| 5.785389 d | 76.01 | 1.26 | 5.22 | 120 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

