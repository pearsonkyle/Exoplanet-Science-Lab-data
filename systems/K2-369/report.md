# K2-369

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49984349 | 2 | 2 min | 25,296 | 2459448 to 2460828 |
| K2 | ktwo206146957 | 1 | 29 min | 2,984 | 2456977 to 2457046 |

## K2-369 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| K2 | 12 | not recovered (fold SNR 4.97) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.97; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-369 b subtracted; 25,177 points over 1380.34 d, white noise 1724 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.991085 d | 940.5 | 0.673 | 5.669 | 8 | candidate |
| 4.048588 d | 951.1 | 0.6 | 5.639 | 8 | candidate |
| 3.678309 d | 495.8 | 1.82 | 5.482 | 9 | candidate |
| 2.541409 d | 630 | 0.808 | 5.295 | 13 | candidate |
| 2.107909 d | 245.1 | 3.29 | 5.287 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-369 b subtracted; 2,876 points over 68.9774 d, white noise 89.89 ppm; periods 0.5 to 34.489 d; the periodogram's noise floor is SNR 4.73. Listed: 33.70426 d (1351 ppm, SNR 18.82, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.70426 d | 1351 | 4.01 | 18.82 | 2 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 1, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 7.2σ (2000 and 927 ppm): an eclipsing binary at 67.4085 d?) |
| 29.66959 d | 2210 | 1.92 | 17.78 | 1 |  (1 transit with data) |
| 22.61522 d | 2017 | 2.46 | 17.08 | 1 | alias (1 transit with data) |
| 12.04075 d | 1481 | 1.31 | 15.36 | 1 | alias (1 transit with data; odd/even depths differ by 10.3σ (1854 and 275 ppm): an eclipsing binary at 24.0815 d?) |
| 22.30624 d | 1622 | 1.48 | 14.86 | 1 |  (1 transit with data; odd/even depths differ by 12.2σ (43 and 2247 ppm): an eclipsing binary at 44.6125 d?) |

![Periodogram, K2](figures/residual_k2.svg)
