# Kepler-1217

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299160628 | 4 | 2 min | 63,792 | 2460480 to 2460584 |
| Kepler | kplr012254378 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1217 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 658 | folded (SNR 23.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 708 transits folded at one period: T0 2455694.92300 ± 0.00153, P 2.0323191 ± 0.00000736 d, 270 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1217 b subtracted; 63,439 points over 104.447 d, white noise 34840 ppm; periods 0.5 to 52.223 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.59568 d | 27850 | 0.992 | 6.429 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 12.79503 d | 21160 | 1.04 | 6.302 | 5 | alias |
| 5.863914 d | 5650 | 3.77 | 6.006 | 17 | candidate |
| 20.51108 d | 18800 | 1.43 | 5.843 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 4.777713 d | 9756 | 0.958 | 5.458 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1217 b subtracted; 64,606 points over 1459.45 d, white noise 522.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.7712 d | 158.9 | 0.402 | 5.569 | 0 |  (0 transits with data) |
| 1.372671 d | 49.08 | 1.56 | 4.818 | 936 | candidate |
| 0.9765547 d | 59.16 | 0.758 | 4.815 | 0 |  (0 transits with data) |
| 1.611389 d | 75.98 | 0.755 | 4.791 | 0 |  (0 transits with data) |
| 0.5787006 d | 63.7 | 0.377 | 4.742 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

