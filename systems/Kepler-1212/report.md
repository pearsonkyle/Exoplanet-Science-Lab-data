# Kepler-1212

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27912642 | 4 | 2 min | 67,399 | 2460368 to 2460584 |
| Kepler | kplr011824786 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1212 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 16.8) | — | 0.01633 +0.00059 −0.00052 | 89.04 +0.67 −0.89 | 0.342 +0.231 −0.231 | 20.22 +1.24 −2.40 | 4.659 +0.106 −0.080 | 267 +20 −17 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455697.60720 ± 0.00415, P 12.9412415 ± 0.000128 d, 241 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1212 b folded, Kepler](figures/Kepler-1212_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1212 b subtracted; 67,068 points over 216.64 d, white noise 22700 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.471538 d | 3878 | 0.683 | 5.452 | 64 | candidate |
| 5.146836 d | 5272 | 1.03 | 5.224 | 21 | alias |
| 11.64711 d | 5737 | 1.8 | 4.964 | 9 | candidate |
| 2.686671 d | 3906 | 1.02 | 4.909 | 35 | candidate |
| 1.259608 d | 1874 | 2.05 | 4.904 | 75 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1212 b subtracted; 64,562 points over 1459.45 d, white noise 396 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.650771 d | 79.09 | 0.562 | 5.371 | 0 |  (0 transits with data) |
| 7.193788 d | 135.1 | 0.829 | 5.269 | 0 |  (0 transits with data) |
| 2.127981 d | 69.69 | 0.869 | 5.133 | 0 |  (0 transits with data) |
| 4.255942 d | 96.44 | 0.89 | 5.096 | 0 |  (0 transits with data) |
| 50.4174 d | 194.1 | 2.71 | 5.087 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

