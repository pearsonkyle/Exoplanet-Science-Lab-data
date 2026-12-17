# Kepler-846

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399911496 | 3 | 2 min | 45,730 | 2460480 to 2460559 |
| Kepler | kplr011288505 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-846 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 16.4) | — | 0.02291 +0.00082 −0.00090 | 89.06 +0.18 −0.17 | 0.586 +0.068 −0.085 | 35.74 +2.14 −2.00 | 3.547 +0.118 −0.114 | 525 +38 −40 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455685.46173 ± 0.00298, P 19.8078807 ± 0.00014 d, 485 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-846 b folded, Kepler](figures/Kepler-846_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-846 b subtracted; 45,460 points over 79.318 d, white noise 29960 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5884233 d | 5771 | 0.281 | 5.319 | 108 | candidate |
| 7.164445 d | 11340 | 0.96 | 5.308 | 8 | candidate |
| 4.899743 d | 10630 | 0.61 | 5.131 | 14 | candidate |
| 15.45286 d | 11850 | 1.4 | 5.059 | 4 | candidate |
| 8.577606 d | 13390 | 0.863 | 5.048 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-846 b subtracted; 51,331 points over 1459.45 d, white noise 514.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.840119 d | 192.2 | 0.608 | 6.089 | 0 |  (0 transits with data) |
| 1.920049 d | 135.1 | 0.533 | 5.717 | 0 |  (0 transits with data) |
| 10.6135 d | 296.5 | 0.598 | 5.666 | 0 |  (0 transits with data) |
| 0.6400171 d | 91.25 | 0.369 | 5.548 | 0 |  (0 transits with data) |
| 11.89778 d | 260.7 | 0.818 | 5.473 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

