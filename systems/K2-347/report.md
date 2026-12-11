# K2-347

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14603874 | 5 | 2 min | 76,971 | 2459500 to 2460286 |
| K2 | ktwo212161956 | 2 | 29 min | 5,402 | 2457140 to 2458302 |

## K2-347 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |
| K2 | 17 | folded (SNR 9.58) | — | 0.03554 +0.00226 −0.00221 | 89.33 +0.47 −0.48 | 0.256 +0.176 −0.181 | 21.57 +0.74 −0.71 | 2.534 +0.102 −0.143 | 1263 +166 −152 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 18 transits folded at one period: T0 2457722.86375 ± 0.00258, P 7.1872260 ± 0.0000552 d, 1350 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-347 b folded, K2](figures/K2-347_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-347 b subtracted; 76,697 points over 785.155 d, white noise 14320 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.40579 d | 5350 | 3.75 | 6.917 | 4 | candidate (one transit deviates (epoch 1, -3.2σ; another planet's transit or a gap's edge?)) |
| 69.34002 d | 11350 | 1.56 | 5.978 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 0.6038284 d | 1103 | 1.32 | 5.832 | 178 | candidate |
| 3.184466 d | 4107 | 0.528 | 5.745 | 31 | candidate |
| 5.253257 d | 4477 | 0.648 | 5.403 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-347 b subtracted; 5,251 points over 1162.71 d, white noise 993.6 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 8.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.21092 d | 24550 | 2.29 | 24.14 | 1 |  (1 transit with data) |
| 36.27109 d | 27110 | 1.52 | 21.23 | 1 | threshold (1 transit with data) |
| 72.15689 d | 8037 | 2.56 | 17.44 | 2 | untested (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 15, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.3σ (13833 and 6641 ppm): an eclipsing binary at 144.3138 d?) |
| 18.15234 d | 20260 | 0.725 | 16.63 | 0 |  (0 transits with data) |
| 17.8047 d | 3400 | 2.84 | 14.01 | 6 | candidate (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 129.1) |

![Periodogram, K2](figures/residual_k2.svg)

