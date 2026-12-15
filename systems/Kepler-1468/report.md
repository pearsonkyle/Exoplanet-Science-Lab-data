# Kepler-1468

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138219758 | 2 | 2 min | 36,418 | 2460507 to 2460559 |
| Kepler | kplr005965819 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1468 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 165 | folded (SNR 19.8) | — | 0.01353 +0.00034 −0.00037 | 86.63 +0.69 −0.63 | 0.574 +0.065 −0.090 | 9.73 +0.63 −0.57 | 5.415 +0.097 −0.067 | 183 +9 −10 | ok, 163 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 176 transits folded at one period: T0 2455695.86105 ± 0.00475, P 8.2397952 ± 0.000093 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1468 b folded, Kepler](figures/Kepler-1468_b_kepler_fold.svg)

## Kepler-1468 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 375 | folded (SNR 13.2) | — | 0.00973 +0.00039 −0.00042 | 84.63 +1.73 −1.41 | 0.521 +0.095 −0.149 | 5.57 +0.41 −0.35 | 4.255 +0.111 −0.130 | 95 +8 −8 | ok, 371 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 407 transits folded at one period: T0 2455695.75420 ± 0.0038, P 3.5455110 ± 0.000032 d, 80.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1468 c folded, Kepler](figures/Kepler-1468_c_kepler_fold.svg)

## Kepler-1468 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 16.5) | — | 0.01487 +0.00046 −0.00049 | 87.78 +0.34 −0.31 | 0.668 +0.050 −0.065 | 17.26 +1.20 −1.04 | 6.637 +0.120 −0.156 | 221 +14 −14 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455702.51275 ± 0.00579, P 19.5907171 ± 0.000269 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1468 d folded, Kepler](figures/Kepler-1468_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1468 b, Kepler-1468 c, Kepler-1468 d subtracted; 36,258 points over 52.6538 d, white noise 25240 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.52913 d | 15970 | 1.27 | 6.19 | 4 | candidate |
| 3.855772 d | 9415 | 1.07 | 5.668 | 12 | candidate |
| 15.00022 d | 18740 | 0.998 | 5.653 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 0.5918263 d | 1948 | 2.91 | 5.505 | 87 | alias |
| 1.762538 d | 7576 | 0.569 | 5.293 | 28 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1468 b, Kepler-1468 c, Kepler-1468 d subtracted; 64,594 points over 1459.45 d, white noise 312.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7415594 d | 33.53 | 1.69 | 7.502 | 1766 | threshold |
| 0.9887505 d | 38.14 | 1.6 | 7.201 | 1318 | threshold |
| 1.483125 d | 43.07 | 1.7 | 6.834 | 882 | alias |
| 2.224663 d | 42.56 | 2.46 | 6.653 | 603 | alias |
| 1.730302 d | 38.57 | 2.27 | 6.541 | 771 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

