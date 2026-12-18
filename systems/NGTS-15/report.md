# NGTS-15

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 1333933 | 4 | 2 min | 68,873 | 2460989 to 2461318 |

## NGTS-15 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | folded (SNR 30.6) | — | 0.10914 +0.00234 −0.00263 | 86.68 +0.48 −0.43 | 0.562 +0.050 −0.065 | 9.73 +0.36 −0.37 | 2.471 +0.050 −0.050 | 11911 +516 −567 | ok, 32 windows |

TESS: too shallow to time transit by transit; all 44 transits folded at one period: T0 2461153.79484 ± 0.00191, P 3.2761814 ± 0.0000656 d, 11300 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (10 velocities: HARPS post-2015 EGGS DRS K5 mask v3.8, 10; left out as too coarse for this planet: Gaia RVS): K 90.69 +14.31 −13.69 m/s, mass 0.6619 +0.1076 −0.0994 M Jup (210.4 M⊕), e held. The catalogue: K 106 m/s, 0.751 M Jup, e 0.

![NGTS-15 b folded, TESS](figures/NGTS-15_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-15 b subtracted; 67,882 points over 329.732 d, white noise 12640 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.563783 d | 2655 | 0.861 | 5.574 | 41 | unstable |
| 8.04921 d | 4630 | 0.802 | 5.151 | 12 | candidate |
| 1.573023 d | 1728 | 1.1 | 5.055 | 61 | candidate |
| 2.044739 d | 2004 | 0.868 | 4.704 | 49 | candidate |
| 1.643439 d | 1296 | 1.67 | 4.618 | 61 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

