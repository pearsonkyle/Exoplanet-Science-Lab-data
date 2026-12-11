# KOI-3503

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138097784 | 9 | 30 min, 10 min, 2 min | 89,326 | 2458711 to 2460559 |
| Kepler | kplr006368175 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## KOI-3503 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 7.17) | — | 0.00715 +0.00068 −0.00060 | 88.76 +0.50 −0.36 | 0.528 +0.147 −0.214 | 24.45 +0.68 −0.71 | 5.671 +0.608 −0.661 | 51 +10 −8 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455702.18386 ± 0.00444, P 21.1869549 ± 0.000223 d, 64.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

![KOI-3503 b folded, Kepler](figures/KOI-3503_b_kepler_fold.svg)

## KOI-3503 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.36) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | not recovered (fold SNR 6.56) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.56; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-3503 b, KOI-3503 c subtracted; 88,913 points over 1847.82 d, white noise 7742 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5077541 d | 1369 | 1.61 | 10.7 | 456 | threshold (secondary eclipse at phase 0.331, 79% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 0.6770181 d | 1179 | 2.02 | 8.791 | 344 | threshold (secondary eclipse at phase 0.477, 82% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |
| 1.015499 d | 1371 | 1.85 | 7.993 | 227 | alias |
| 0.8462667 d | 1172 | 2.07 | 7.947 | 277 | threshold |
| 1.523257 d | 1537 | 2.01 | 7.603 | 153 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-3503 b, KOI-3503 c subtracted; 64,569 points over 1459.45 d, white noise 158.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.1391 d | 56.3 | 4.27 | 5.764 | 38 | unstable |
| 3.471719 d | 37.1 | 0.838 | 5.386 | 0 |  (0 transits with data) |
| 13.38057 d | 49.5 | 1.75 | 5.244 | 99 | candidate |
| 1.396924 d | 30.37 | 0.481 | 5.238 | 0 |  (0 transits with data) |
| 6.55075 d | 38.88 | 1.33 | 5.134 | 131 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

