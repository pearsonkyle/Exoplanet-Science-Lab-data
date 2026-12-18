# Kepler-1362

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121660595 | 2 | 2 min | 32,605 | 2460480 to 2460533 |
| Kepler | kplr005609593 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1362 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.75) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | folded (SNR 12.4) | — | 0.02922 +0.00127 −0.00132 | 89.73 +0.03 −0.03 | 0.701 +0.044 −0.045 | 146.65 +5.96 −5.63 | 5.339 +0.190 −0.203 | 854 +76 −75 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 10 transits folded at one period: T0 2455748.75281 ± 0.00459, P 136.2055378 ± 0.00153 d, 716 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1362 b folded, Kepler](figures/Kepler-1362_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1362 b subtracted; 32,370 points over 53.2489 d, white noise 41860 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.97078 d | 44440 | 0.787 | 5.717 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 11.8643 d | 23220 | 0.862 | 5.342 | 5 | candidate (single event: one transit carries 51% of the SNR²) |
| 1.551362 d | 15100 | 0.347 | 5.264 | 28 | candidate |
| 3.765473 d | 21510 | 0.394 | 5.237 | 12 | candidate |
| 7.701654 d | 22430 | 0.843 | 5.139 | 5 | candidate (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1362 b subtracted; 62,947 points over 1421.2 d, white noise 529.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.3541 d | 426.2 | 1.05 | 5.99 | 11 | candidate |
| 9.850739 d | 210.9 | 1.04 | 5.926 | 14 | candidate |
| 26.95061 d | 385.3 | 0.691 | 5.712 | 0 |  (0 transits with data) |
| 49.46218 d | 330.2 | 1.92 | 5.35 | 24 | candidate |
| 1.2347 d | 100.3 | 0.479 | 5.349 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

