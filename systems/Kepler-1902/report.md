# Kepler-1902

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63370825 | 8 | 2 min, 10 min, 3 min | 104,317 | 2459391 to 2460559 |
| Kepler | kplr006609270 | 12 | 29 min | 47,756 | 2455277 to 2456424 |

## Kepler-1902 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 2.34) | — | — | — | — | — | — | — | not run |
| Kepler | 259 | folded (SNR 14.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 278 transits folded at one period: T0 2455851.90670 ± 0.00157, P 3.8222788 ± 0.0000181 d, 288 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1902 b subtracted; 103,955 points over 1168.55 d, white noise 58210 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.91135 d | 104800 | 0.524 | 6.792 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 0.5107973 d | 2643 | 4.86 | 6.521 | 413 | candidate |
| 47.31707 d | 33990 | 2.85 | 5.921 | 4 | candidate |
| 9.219656 d | 13850 | 2 | 4.99 | 23 | candidate |
| 4.325599 d | 18720 | 0.331 | 4.724 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1902 b subtracted; 47,621 points over 1147.45 d, white noise 557.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.03658 d | 385 | 2.08 | 10.16 | 64 | threshold |
| 30.07292 d | 482.3 | 1.96 | 8.72 | 32 | alias |
| 60.14481 d | 668.3 | 1.65 | 8.034 | 17 | alias |
| 45.1105 d | 604.7 | 1.45 | 8.016 | 22 | alias |
| 95.79536 d | 605.3 | 2.89 | 7.514 | 11 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 13.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

