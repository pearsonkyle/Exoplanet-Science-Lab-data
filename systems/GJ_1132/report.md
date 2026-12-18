# GJ 1132

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 101955023 | 6 | 2 min | 94,047 | 2458544 to 2461073 |

## GJ 1132 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 83 | folded (SNR 49.4) | — | 0.04888 +0.00059 −0.00068 | 88.41 +0.34 −0.27 | 0.428 +0.058 −0.078 | 15.46 +0.55 −0.46 | 0.770 +0.007 −0.007 | 2389 +58 −66 | ok, 83 windows |

TESS: too shallow to time transit by transit; all 96 transits folded at one period: T0 2459808.76291 ± 0.000665, P 1.6289291 ± 0.00000148 d, 2540 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (139 velocities: HARPS post-2015, 118; ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 5; ESPRESSO18 SINGLEHR21 · DRS 3.3.10, 16; left out as too coarse for this planet: Gaia RVS): K 2.51 +0.73 −0.72 m/s, mass 0.0048 +0.0013 −0.0013 M Jup (1.5 M⊕), e 0.179 +0.155 −0.095 (consistent with zero: under 0.431 at 95%). The catalogue: K 2.98 m/s, 0.00578 M Jup, e 0.0118. Also fitted as velocity signals: GJ 1132 c (K 2.8 m/s).

![GJ 1132 b folded, TESS](figures/GJ_1132_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 1132 b subtracted; 93,670 points over 2528.33 d, white noise 1864 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 7.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.16738 d | 1798 | 6.36 | 9.483 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 42.96137 d | 1797 | 6.36 | 9.482 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 50.95419 d | 1765 | 7.52 | 9.477 | 3 | candidate (single event: one transit carries 74% of the SNR²) |
| 81.14926 d | 1791 | 6.36 | 9.475 | 2 | untested (single event: one transit carries 76% of the SNR²) |
| 60.86194 d | 1791 | 6.36 | 9.475 | 2 | candidate (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

