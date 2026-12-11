# K2-111

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14227229 | 3 | 2 min, 3 min | 31,917 | 2460209 to 2461062 |
| K2 | ktwo210894022 | 1 | 29 min | 2,950 | 2457062 to 2457133 |

## K2-111 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.66) | — | — | — | — | — | — | — | not run |
| K2 | 11 | not recovered (fold SNR 5) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.66; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-111 b subtracted; 31,740 points over 852.942 d, white noise 1332 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 3.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.872285 d | 404.2 | 1.74 | 5.941 | 10 | unstable |
| 0.5132583 d | 346.1 | 0.249 | 5.792 | 89 | candidate |
| 5.090911 d | 322.3 | 3 | 5.63 | 8 | unstable |
| 1.399516 d | 300.3 | 0.678 | 5.127 | 34 | candidate |
| 1.571143 d | 264 | 1.02 | 5.107 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-111 b subtracted; 2,823 points over 70.7348 d, white noise 96.05 ppm; periods 0.5 to 35.367 d; the periodogram's noise floor is SNR 19.8. Listed: 21.26242 d (5323 ppm, SNR 80.07, 3 transits); 15.25583 d (3802 ppm, SNR 67.41, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.26242 d | 5323 | 4.57 | 80.07 | 3 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 614.0; odd/even depths differ by 12.1σ; odd/even depths differ by 10.1σ (4762 and 6103 ppm): an eclipsing binary at 42.5248 d?; odd/even transits offset by 104.4 min (14.2σ): an eccentric eclipsing binary at 42.5248 d?) |
| 22.69636 d | 9455 | 1.7 | 77.75 | 1 | alias (1 transit with data) |
| 23.19602 d | 9568 | 1.71 | 76.35 | 1 |  (1 transit with data) |
| 24.52713 d | 8995 | 2.24 | 75.42 | 1 |  (1 transit with data) |
| 27.22311 d | 9172 | 2.14 | 75.2 | 1 |  (1 transit with data; odd/even depths differ by 49.6σ (-700 and 9172 ppm): an eclipsing binary at 54.4462 d?) |

![Periodogram, K2](figures/residual_k2.svg)

