# Ross 176

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 193336820 | 9 | 30 min, 10 min, 2 min | 103,235 | 2458683 to 2460584 |

## Ross 176 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 29.8) | — | 0.03288 +0.00062 −0.00066 | 87.88 +0.21 −0.21 | 0.666 +0.036 −0.043 | 17.99 +0.77 −0.72 | 1.680 +0.027 −0.027 | 1081 +41 −43 | ok, 45 windows |

TESS: too shallow to time transit by transit; all 52 transits folded at one period: T0 2459634.50323 ± 0.00148, P 5.0066277 ± 0.0000135 d, 1020 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 482.2 m/s, mass < 2.683 M Jup (95%), e held. The catalogue: K 2.55 m/s, 0.01437883 M Jup, e 0.25.

![Ross 176 b folded, TESS](figures/Ross_176_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Ross 176 b subtracted; 102,798 points over 1900.95 d, white noise 618.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.08944 d | 673.4 | 1.57 | 6.605 | 4 | alias |
| 61.39296 d | 673.4 | 1.57 | 6.605 | 4 | alias |
| 82.07482 d | 666.2 | 1.32 | 6.284 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 43.43874 d | 448.5 | 2.79 | 5.701 | 5 | candidate |
| 17.24586 d | 482 | 0.681 | 5.663 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

