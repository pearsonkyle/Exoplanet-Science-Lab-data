# Kepler-1555

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158492133 | 2 | 2 min | 30,298 | 2460480 to 2460559 |
| Kepler | kplr009272070 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1555 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 12.6) | — | 0.01383 +0.00057 −0.00066 | 86.08 +0.69 −0.57 | 0.695 +0.058 −0.084 | 10.15 +0.73 −0.65 | 4.499 +0.292 −0.200 | 191 +16 −18 | ok, 172 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 179 transits folded at one period: T0 2455690.23377 ± 0.00357, P 8.1049059 ± 0.0000686 d, 153 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1555 b folded, Kepler](figures/Kepler-1555_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1555 b subtracted; 30,124 points over 79.3179 d, white noise 39470 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5600183 d | 5234 | 2.66 | 7.137 | 75 | threshold |
| 0.7465378 d | 5906 | 2.22 | 5.999 | 59 | alias |
| 0.9333853 d | 6595 | 2.12 | 5.517 | 45 | candidate |
| 1.123544 d | 6227 | 2.25 | 5.099 | 39 | candidate |
| 2.799915 d | 9657 | 2.25 | 5.039 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1555 b subtracted; 64,565 points over 1459.45 d, white noise 404.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.56976 d | 166.6 | 0.771 | 6.088 | 0 |  (0 transits with data) |
| 5.398635 d | 135.5 | 0.709 | 5.662 | 0 |  (0 transits with data) |
| 7.420265 d | 141.6 | 0.854 | 5.526 | 0 |  (0 transits with data) |
| 2.994944 d | 67.8 | 1.37 | 5.25 | 338 | candidate |
| 11.4666 d | 74.78 | 4.28 | 5.227 | 116 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

