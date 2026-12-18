# Kepler-1282

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159301148 | 2 | 2 min | 31,095 | 2460480 to 2460559 |
| Kepler | kplr009827149 | 14 | 29 min | 54,963 | 2455185 to 2456424 |

## Kepler-1282 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 540 | folded (SNR 20.1) | — | 0.01539 +0.00052 −0.00064 | 86.36 +1.11 −0.86 | 0.503 +0.091 −0.139 | 7.89 +0.42 −0.39 | 1.828 +0.080 −0.073 | 237 +16 −19 | ok, 533 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 573 transits folded at one period: T0 2455804.50987 ± 0.0015, P 2.1319349 ± 0.00000894 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1282 b folded, Kepler](figures/Kepler-1282_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1282 b subtracted; 30,916 points over 79.3181 d, white noise 38710 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.05551 d | 16230 | 4.16 | 5.684 | 3 | alias (single event: one transit carries 86% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (26878 and 7956 ppm): an eclipsing binary at 40.1110 d?) |
| 4.497595 d | 15250 | 0.62 | 5.189 | 10 | candidate |
| 3.34445 d | 12910 | 0.575 | 5.11 | 14 | candidate |
| 1.82249 d | 9742 | 0.562 | 5.038 | 24 | candidate |
| 0.929306 d | 5672 | 0.886 | 5.019 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1282 b subtracted; 54,780 points over 1238.54 d, white noise 430.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.970381 d | 131.2 | 1.28 | 5.909 | 110 | candidate |
| 5.747113 d | 120.3 | 1.37 | 5.698 | 160 | candidate |
| 12.16183 d | 134.5 | 2.25 | 5.682 | 95 | candidate |
| 1.430751 d | 82.07 | 0.627 | 5.256 | 0 |  (0 transits with data) |
| 1.304041 d | 98.98 | 0.381 | 5.183 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

