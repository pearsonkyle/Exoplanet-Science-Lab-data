# Kepler-931

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272945038 | 4 | 2 min | 74,625 | 2460313 to 2460559 |
| Kepler | kplr007220429 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-931 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 27.2) | — | 0.01526 +0.00042 −0.00041 | 89.02 +0.59 −0.54 | 0.350 +0.152 −0.204 | 20.30 +1.09 −1.48 | 2.881 +0.040 −0.039 | 233 +13 −12 | ok, 165 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 180 transits folded at one period: T0 2455695.73659 ± 0.00248, P 8.0375408 ± 0.0000473 d, 226 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-931 b folded, Kepler](figures/Kepler-931_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-931 b subtracted; 74,314 points over 246.344 d, white noise 13410 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.0226 d | 3953 | 3.73 | 5.711 | 5 | candidate |
| 3.369066 d | 2797 | 1.15 | 5.573 | 32 | candidate |
| 5.800311 d | 5866 | 0.448 | 5.269 | 17 | candidate |
| 3.217375 d | 1443 | 3.31 | 4.998 | 32 | alias |
| 3.519342 d | 3470 | 0.64 | 4.834 | 28 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-931 b subtracted; 64,583 points over 1459.45 d, white noise 231.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.767156 d | 85 | 0.732 | 5.697 | 0 |  (0 transits with data) |
| 0.9970857 d | 38.7 | 0.517 | 5.603 | 0 |  (0 transits with data) |
| 0.7913022 d | 27.4 | 0.721 | 5.245 | 0 |  (0 transits with data) |
| 3.553362 d | 58.05 | 0.697 | 5.148 | 0 |  (0 transits with data) |
| 6.50723 d | 43.67 | 2.09 | 4.968 | 203 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

