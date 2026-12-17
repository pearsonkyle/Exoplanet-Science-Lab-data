# Kepler-748

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137545963 | 2 | 2 min | 35,798 | 2460313 to 2460367 |
| Kepler | kplr001725016 | 14 | 29 min | 54,967 | 2455185 to 2456424 |

## Kepler-748 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| Kepler | 152 | folded (SNR 19) | — | 0.02020 +0.00059 −0.00060 | 86.65 +0.52 −0.46 | 0.683 +0.050 −0.071 | 11.68 +0.80 −0.68 | 3.678 +0.111 −0.103 | 408 +24 −24 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 166 transits folded at one period: T0 2455803.31173 ± 0.00311, P 7.4074279 ± 0.0000644 d, 348 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-748 b folded, Kepler](figures/Kepler-748_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-748 b subtracted; 35,587 points over 54.5766 d, white noise 36010 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 2.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6393085 d | 20340 | 1.46 | 12.71 | 79 | threshold (secondary eclipse at phase 0.491, 88% of the transit's depth (SNR 11.0): a companion that bright is a star (eclipsing binary)) |
| 0.9589889 d | 20170 | 1.53 | 10.39 | 52 | threshold (secondary eclipse at phase 0.343, 88% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |
| 0.7991259 d | 17870 | 1.44 | 9.849 | 62 | threshold (secondary eclipse at phase 0.787, 92% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 1.278635 d | 22380 | 1.36 | 9.714 | 40 | alias (secondary eclipse at phase 0.244, 91% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 1.118755 d | 18030 | 1.6 | 8.934 | 47 | threshold (secondary eclipse at phase 0.428, 93% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-748 b subtracted; 54,805 points over 1238.54 d, white noise 550.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.842553 d | 211.8 | 1.02 | 5.709 | 11 | candidate |
| 11.7016 d | 233.7 | 1.09 | 5.55 | 24 | candidate |
| 2.566883 d | 177.4 | 0.392 | 5.474 | 0 |  (0 transits with data) |
| 4.835059 d | 120.2 | 1.2 | 4.716 | 96 | alias |
| 3.716424 d | 131.7 | 0.756 | 4.712 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

