# Kepler-1461

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279915288 | 2 | 2 min | 29,525 | 2460480 to 2460533 |
| Kepler | kplr007510820 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1461 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| Kepler | 47 | folded (SNR 15.2) | — | 0.02171 +0.00079 −0.00076 | 89.83 +0.11 −0.14 | 0.162 +0.128 −0.110 | 54.76 +1.40 −1.51 | 4.103 +0.095 −0.093 | 471 +35 −33 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455685.85340 ± 0.00356, P 29.3493230 ± 0.000248 d, 466 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1461 b folded, Kepler](figures/Kepler-1461_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1461 b subtracted; 29,334 points over 53.2488 d, white noise 38840 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.55858 d | 27180 | 0.531 | 5.289 | 5 | candidate |
| 3.04673 d | 15160 | 0.65 | 5.238 | 13 | candidate |
| 1.996647 d | 9755 | 0.916 | 4.975 | 20 | candidate |
| 19.01277 d | 24410 | 1.24 | 4.956 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 1.263271 d | 11250 | 0.428 | 4.919 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1461 b subtracted; 64,610 points over 1459.45 d, white noise 534.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.58404 d | 173.7 | 1.88 | 6.268 | 122 | candidate |
| 3.482622 d | 173.8 | 0.551 | 5.972 | 0 |  (0 transits with data) |
| 5.292026 d | 118.4 | 1.69 | 5.768 | 246 | alias |
| 21.16827 d | 215.7 | 2.01 | 5.5 | 57 | alias |
| 13.94433 d | 143.8 | 2.54 | 5.364 | 97 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

