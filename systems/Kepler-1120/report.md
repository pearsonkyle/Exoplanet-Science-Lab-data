# Kepler-1120

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159573412 | 2 | 2 min | 35,811 | 2460507 to 2460559 |
| Kepler | kplr006774537 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1120 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 4.19) | — | — | — | — | — | — | — | not run |
| Kepler | 451 | folded (SNR 27.1) | — | 0.01662 +0.00086 −0.00082 | 88.76 +0.88 −0.96 | 0.231 +0.170 −0.164 | 10.67 +0.43 −0.44 | 2.074 +0.090 −0.101 | 276 +29 −27 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 490 transits folded at one period: T0 2455694.54924 ± 0.00164, P 2.9490237 ± 0.0000115 d, 289 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1120 b folded, Kepler](figures/Kepler-1120_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1120 b subtracted; 35,627 points over 52.6509 d, white noise 30960 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6021356 d | 7040 | 0.314 | 5.431 | 84 | alias |
| 2.714668 d | 8689 | 1.02 | 5.316 | 16 | candidate |
| 1.140961 d | 7907 | 0.433 | 5.255 | 45 | candidate |
| 2.309149 d | 10980 | 0.446 | 5.192 | 22 | candidate |
| 14.03204 d | 11680 | 2.1 | 5.084 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1120 b subtracted; 64,572 points over 1459.45 d, white noise 383.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.40546 d | 156.7 | 2.6 | 5.985 | 54 | candidate |
| 6.308976 d | 79.2 | 2.26 | 5.679 | 212 | candidate |
| 2.291674 d | 97.83 | 0.481 | 5.409 | 0 |  (0 transits with data) |
| 1.256977 d | 62.15 | 0.573 | 5.025 | 0 |  (0 transits with data) |
| 0.7638913 d | 57.75 | 0.368 | 4.805 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

