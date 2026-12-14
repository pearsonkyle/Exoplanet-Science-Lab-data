# Kepler-1172

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122507231 | 2 | 2 min | 33,968 | 2460313 to 2460533 |
| Kepler | kplr002439243 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1172 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 18.8) | — | 0.02934 +0.00104 −0.00098 | 89.51 +0.32 −0.30 | 0.349 +0.170 −0.225 | 40.96 +2.61 −3.28 | 4.665 +0.150 −0.144 | 861 +62 −56 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455794.15717 ± 0.00399, P 26.0200475 ± 0.00029 d, 860 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1172 b folded, Kepler](figures/Kepler-1172_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1172 b subtracted; 33,753 points over 220.276 d, white noise 71170 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9402147 d | 42710 | 1.01 | 9.824 | 50 | threshold (secondary eclipse at phase 0.454, 97% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 0.683478 d | 35380 | 0.744 | 8.023 | 66 | threshold |
| 0.598587 d | 28970 | 0.869 | 7.812 | 81 | threshold |
| 0.6905332 d | 35760 | 0.634 | 7.699 | 70 | threshold (secondary eclipse at phase 0.555, 97% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 0.5128216 d | 28750 | 0.737 | 7.699 | 93 | threshold |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1172 b subtracted; 54,777 points over 1238.54 d, white noise 804.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5128366 d | 120.6 | 0.626 | 7.137 | 0 | threshold (0 transits with data) |
| 0.9407493 d | 152.8 | 0.698 | 7.036 | 0 |  (0 transits with data) |
| 0.5226392 d | 95.11 | 0.982 | 6.968 | 6 | candidate |
| 8.036535 d | 362.9 | 0.904 | 6.597 | 0 |  (0 transits with data) |
| 0.8547239 d | 126.9 | 0.732 | 6.249 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

