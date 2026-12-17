# Kepler-829

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123451768 | 3 | 2 min | 48,112 | 2460313 to 2460533 |
| Kepler | kplr006924203 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-829 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 192 | folded (SNR 24.1) | — | 0.02131 +0.00087 −0.00081 | 86.88 +0.28 −0.26 | 0.773 +0.033 −0.041 | 14.24 +0.70 −0.68 | 2.472 +0.124 −0.111 | 454 +38 −34 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 211 transits folded at one period: T0 2455691.01960 ± 0.002, P 6.8834064 ± 0.0000326 d, 377 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-829 b folded, Kepler](figures/Kepler-829_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-829 b subtracted; 47,777 points over 220.278 d, white noise 17100 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.57275 d | 6009 | 2.32 | 5.526 | 5 | candidate |
| 2.335662 d | 4246 | 0.694 | 5.203 | 27 | candidate |
| 3.8489 d | 2704 | 2.79 | 5.167 | 17 | candidate |
| 17.44375 d | 7576 | 1.41 | 5.032 | 4 | candidate |
| 3.319576 d | 4305 | 0.879 | 4.922 | 20 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-829 b subtracted; 64,593 points over 1459.45 d, white noise 427.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.121295 d | 141.9 | 0.64 | 6.303 | 0 |  (0 transits with data) |
| 17.78909 d | 208.7 | 1.16 | 6.045 | 27 | candidate |
| 3.380417 d | 101.2 | 0.785 | 5.428 | 0 |  (0 transits with data) |
| 2.535336 d | 85.35 | 0.713 | 5.091 | 0 |  (0 transits with data) |
| 1.680771 d | 67.11 | 0.767 | 5.074 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

