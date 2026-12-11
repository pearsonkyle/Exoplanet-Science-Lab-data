# Kepler-1028

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416265126 | 5 | 2 min | 80,446 | 2460313 to 2460559 |
| Kepler | kplr011657891 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1028 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 4.43) | — | — | — | — | — | — | — | not run |
| Kepler | 529 | folded (SNR 29.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 571 transits folded at one period: T0 2455695.15026 ± 0.00133, P 2.5146231 ± 0.00000792 d, 198 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1028 b subtracted; 79,978 points over 246.343 d, white noise 12950 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.379892 d | 2271 | 0.502 | 5.121 | 80 | candidate |
| 13.63256 d | 3641 | 1.83 | 4.874 | 8 | candidate |
| 10.19857 d | 3040 | 1.66 | 4.649 | 12 | candidate |
| 7.560958 d | 2568 | 1.77 | 4.594 | 15 | candidate |
| 1.283123 d | 910.4 | 1.94 | 4.183 | 90 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1028 b subtracted; 64,605 points over 1459.45 d, white noise 234.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.38684 d | 242.2 | 1.51 | 6.558 | 15 | candidate |
| 3.458181 d | 45.42 | 1.47 | 5.698 | 369 | candidate |
| 3.674705 d | 50.41 | 0.986 | 5.088 | 3 | candidate |
| 1.084859 d | 45.84 | 0.352 | 5.085 | 0 |  (0 transits with data) |
| 2.305475 d | 46.98 | 0.693 | 5.006 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

