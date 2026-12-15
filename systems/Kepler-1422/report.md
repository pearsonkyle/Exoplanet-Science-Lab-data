# Kepler-1422

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27009720 | 2 | 2 min | 33,238 | 2460507 to 2460559 |
| Kepler | kplr010924562 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1422 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | folded (SNR 8.61) | — | 0.01353 +0.00067 −0.00073 | 89.20 +0.53 −0.51 | 0.279 +0.162 −0.185 | 20.05 +1.07 −1.12 | 6.840 +0.311 −0.297 | 183 +19 −19 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 67 transits folded at one period: T0 2455800.67128 ± 0.00825, P 18.6051344 ± 0.000429 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1422 b folded, Kepler](figures/Kepler-1422_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1422 b subtracted; 33,078 points over 52.6541 d, white noise 38210 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.211014 d | 16770 | 0.314 | 5.737 | 22 | candidate |
| 10.91794 d | 21920 | 1.18 | 5.405 | 3 | candidate |
| 0.5045618 d | 10090 | 0.182 | 5.288 | 88 | alias |
| 14.86259 d | 20980 | 1.21 | 5.072 | 3 | candidate |
| 2.927266 d | 9986 | 0.901 | 4.959 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1422 b subtracted; 54,784 points over 1238.54 d, white noise 476.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.22563 d | 232.9 | 1.09 | 5.505 | 16 | candidate (odd/even depths differ by 3.1σ) |
| 7.970021 d | 156.7 | 1.16 | 5.259 | 44 | candidate |
| 13.3813 d | 164.4 | 1.69 | 5.24 | 84 | candidate |
| 1.906507 d | 94.75 | 0.72 | 5.157 | 0 |  (0 transits with data) |
| 0.9532642 d | 86.37 | 0.422 | 5.107 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

