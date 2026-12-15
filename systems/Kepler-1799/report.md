# Kepler-1799

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298961646 | 8 | 2 min | 122,994 | 2460286 to 2460584 |
| Kepler | kplr012505076 | 16 | 29 min | 63,173 | 2455003 to 2456424 |

## Kepler-1799 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | folded (SNR 16.2) | — | 0.02136 +0.00071 −0.00067 | 88.73 +0.81 −0.81 | 0.327 +0.168 −0.202 | 14.72 +0.75 −1.12 | 5.987 +0.117 −0.117 | 456 +31 −28 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 119 transits folded at one period: T0 2455709.31612 ± 0.00521, P 11.9297706 ± 0.000151 d, 402 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1799 b folded, Kepler](figures/Kepler-1799_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1799 b subtracted; 122,246 points over 298.536 d, white noise 62850 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.86291 d | 13090 | 2.17 | 5.715 | 11 | alias |
| 0.6864107 d | 4802 | 0.743 | 5.597 | 243 | candidate |
| 29.13858 d | 19320 | 1.94 | 5.579 | 5 | candidate |
| 4.662112 d | 10410 | 0.973 | 5.422 | 37 | candidate |
| 7.446254 d | 12780 | 0.999 | 5.421 | 24 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1799 b subtracted; 63,003 points over 1421.2 d, white noise 815.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.006153 d | 167.6 | 0.329 | 5.499 | 0 |  (0 transits with data) |
| 2.997254 d | 247.6 | 0.433 | 5.404 | 0 |  (0 transits with data) |
| 10.10517 d | 232.9 | 1.55 | 5.219 | 124 | alias |
| 4.295784 d | 219.7 | 0.738 | 5.211 | 0 |  (0 transits with data) |
| 8.175388 d | 254.4 | 0.911 | 4.884 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

