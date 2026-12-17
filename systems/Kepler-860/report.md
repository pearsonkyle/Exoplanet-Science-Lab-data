# Kepler-860

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271774166 | 1 | 2 min | 16,642 | 2460507 to 2460533 |
| Kepler | kplr009597806 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-860 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 221 | folded (SNR 52.6) | — | 0.02605 +0.00041 −0.00040 | 89.46 +0.37 −0.48 | 0.140 +0.118 −0.096 | 14.79 +0.29 −0.33 | 2.670 +0.038 −0.039 | 679 +21 −21 | ok, 205 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 240 transits folded at one period: T0 2455802.64716 ± 0.00225, P 5.1013774 ± 0.0000321 d, 765 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-860 b folded, Kepler](figures/Kepler-860_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-860 b subtracted; 16,539 points over 26.5849 d, white noise 34920 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5997044 d | 10370 | 2.36 | 7.099 | 41 | alias |
| 0.7996056 d | 11450 | 2.56 | 7 | 30 | alias |
| 1.198485 d | 12830 | 2.26 | 5.927 | 20 | alias |
| 1.398211 d | 11250 | 2.84 | 5.613 | 17 | candidate |
| 0.9996744 d | 10750 | 2.36 | 5.521 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-860 b subtracted; 54,779 points over 1238.54 d, white noise 432.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.56771 d | 342.4 | 2.64 | 6.528 | 16 | alias |
| 35.28985 d | 313.7 | 1.44 | 6.341 | 31 | candidate |
| 0.7755325 d | 85.05 | 0.363 | 5.694 | 0 |  (0 transits with data) |
| 1.925361 d | 111.1 | 0.504 | 5.553 | 0 |  (0 transits with data) |
| 2.363408 d | 110.3 | 0.576 | 5.302 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

