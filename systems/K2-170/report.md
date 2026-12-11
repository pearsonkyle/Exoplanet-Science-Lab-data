# K2-170

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188509935 | 2 | 2 min | 25,846 | 2459448 to 2460828 |
| K2 | ktwo206008091 | 1 | 29 min | 3,046 | 2456978 to 2457046 |

## K2-170 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 7.26) | — | 0.01106 +0.00101 −0.00100 | 89.15 +0.57 −0.87 | 0.232 +0.226 −0.154 | 15.45 +1.28 −1.11 | 3.615 +0.328 −0.360 | 122 +23 −21 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 9 transits folded at one period: T0 2457008.87418 ± 0.00517, P 7.5837867 ± 0.00199 d, 147 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-170 b folded, K2](figures/K2-170_b_k2_fold.svg)

## K2-170 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| K2 | 5 | not recovered (fold SNR 6.51) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.51; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-170 b, K2-170 c subtracted; 25,730 points over 1380.7 d, white noise 3366 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.321107 d | 2072 | 1.39 | 6.531 | 5 | alias (single event: one transit carries 65% of the SNR²) |
| 6.338338 d | 2041 | 1.11 | 6.468 | 6 | alias (single event: one transit carries 52% of the SNR²) |
| 2.101233 d | 1438 | 0.773 | 6.375 | 16 | candidate |
| 2.08066 d | 1138 | 1.25 | 6.202 | 16 | candidate |
| 3.953651 d | 1505 | 1.03 | 6.028 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-170 b, K2-170 c subtracted; 2,979 points over 68.4258 d, white noise 102.6 ppm; periods 0.5 to 34.213 d; the periodogram's noise floor is SNR 5.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.13335 d | 2416 | 0.814 | 19.47 | 0 |  (0 transits with data) |
| 15.43193 d | 2708 | 0.616 | 19.46 | 0 |  (0 transits with data) |
| 19.47888 d | 2378 | 1.11 | 19.2 | 0 | residue (0 transits with data) |
| 28.94813 d | 2399 | 1.26 | 18.86 | 0 |  (0 transits with data) |
| 31.41082 d | 2387 | 1.29 | 18.81 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

