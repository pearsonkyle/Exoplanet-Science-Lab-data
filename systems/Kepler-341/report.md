# Kepler-341

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159179987 | 5 | 2 min | 84,354 | 2460313 to 2460559 |
| Kepler | kplr007747425 | 24 | 29 min, 59 s | 539,591 | 2454965 to 2456424 |

## Kepler-341 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 243 | folded (SNR 12.3) | — | 0.00976 +0.00054 −0.00059 | 88.23 +1.10 −0.92 | 0.333 +0.160 −0.210 | 10.68 +0.46 −0.43 | 3.502 +0.235 −0.199 | 95 +11 −11 | ok, 120 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 261 transits folded at one period: T0 2455693.10561 ± 0.00319, P 5.1956030 ± 0.0000394 d, 84.5 ppm in the fold.

Kepler fit: 120 of 240 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-341 b folded, Kepler](figures/Kepler-341_b_kepler_fold.svg)

## Kepler-341 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.62) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 26.6) | — | 0.01507 +0.00033 −0.00031 | 89.12 +0.55 −0.59 | 0.222 +0.135 −0.137 | 14.36 +0.38 −0.55 | 4.205 +0.061 −0.059 | 227 +10 −9 | ok, 155 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455697.26175 ± 0.00366, P 8.0103699 ± 0.0000696 d, 214 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-341 c folded, Kepler](figures/Kepler-341_c_kepler_fold.svg)

## Kepler-341 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 16.2) | — | 0.01451 +0.00050 −0.00050 | 89.43 +0.30 −0.22 | 0.331 +0.115 −0.171 | 33.04 +1.17 −1.44 | 6.143 +0.132 −0.163 | 210 +15 −14 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455696.19200 ± 0.00525, P 27.6666241 ± 0.000345 d, 208 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-341 d folded, Kepler](figures/Kepler-341_d_kepler_fold.svg)

## Kepler-341 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.57) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 15.3) | — | 0.01477 +0.00061 −0.00061 | 89.45 +0.23 −0.18 | 0.424 +0.124 −0.168 | 43.75 +1.91 −1.79 | 6.869 +0.234 −0.448 | 218 +18 −18 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455701.31692 ± 0.00545, P 42.4717059 ± 0.000549 d, 226 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-341 e folded, Kepler](figures/Kepler-341_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-341 b, Kepler-341 c, Kepler-341 d, Kepler-341 e subtracted; 83,861 points over 246.344 d, white noise 19520 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.73744 d | 11470 | 3.7 | 6.92 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 8.220576 d | 4448 | 2.74 | 6.536 | 14 | unstable |
| 27.26527 d | 5666 | 6.15 | 6.037 | 3 | residue (single event: one transit carries 72% of the SNR²) |
| 12.14095 d | 5394 | 2.34 | 5.974 | 9 | candidate |
| 18.9497 d | 5836 | 1.67 | 4.745 | 7 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-341 b, Kepler-341 c, Kepler-341 d, Kepler-341 e subtracted; 538,096 points over 1459.45 d, white noise 277.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9062646 d | 32.59 | 0.849 | 5.431 | 377 | alias |
| 3.138234 d | 70.93 | 0.575 | 5.21 | 111 | candidate |
| 1.710558 d | 56.69 | 0.479 | 5.136 | 198 | alias |
| 3.408403 d | 42.4 | 1.66 | 5.12 | 366 | alias |
| 1.058971 d | 42 | 0.521 | 5.059 | 321 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

