# K2-210

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 388801714 | 3 | 2 min | 42,099 | 2459448 to 2460233 |
| K2 | ktwo220250254 | 1 | 29 min | 3,452 | 2457392 to 2457471 |

## K2-210 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| K2 | 117 | folded (SNR 11) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 138 transits folded at one period: T0 2457431.59341 ± 0.000683, P 0.5702197 ± 0.0000172 d, 102 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-210 b subtracted; 41,913 points over 785.283 d, white noise 1826 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.02528 d | 1092 | 1.19 | 6.046 | 4 | candidate |
| 20.128 d | 1337 | 1.05 | 6.001 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 10.93267 d | 647.8 | 2.01 | 5.978 | 6 | candidate |
| 6.421393 d | 813.5 | 0.734 | 5.907 | 11 | candidate |
| 1.791267 d | 181.4 | 4.74 | 5.808 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-210 b subtracted; 3,395 points over 78.5396 d, white noise 85.24 ppm; periods 0.5 to 39.27 d; the periodogram's noise floor is SNR 4.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.59748 d | 938.1 | 2.6 | 19.07 | 2 | residue (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 6.2σ (549 and 1128 ppm): an eclipsing binary at 75.1950 d?) |
| 29.73117 d | 1250 | 1.87 | 18.47 | 1 |  (1 transit with data; odd/even depths differ by 11.8σ (-23 and 1220 ppm): an eclipsing binary at 59.4623 d?) |
| 31.20884 d | 1190 | 1.9 | 18.46 | 1 |  (1 transit with data) |
| 28.7504 d | 1214 | 1.94 | 18.39 | 1 | residue (1 transit with data; odd/even depths differ by 11.1σ (24 and 1213 ppm): an eclipsing binary at 57.5008 d?) |
| 32.67419 d | 1058 | 1.93 | 18.33 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
