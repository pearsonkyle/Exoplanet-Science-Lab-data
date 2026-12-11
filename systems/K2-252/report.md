# K2-252

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 152868838 | 3 | 2 min | 40,977 | 2459282 to 2460799 |
| K2 | ktwo228763938 | 1 | 29 min | 2,327 | 2457583 to 2457652 |

## K2-252 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| K2 | 4 | not recovered (fold SNR 4.41) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.41; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-252 b subtracted; 40,813 points over 1516.49 d, white noise 3293 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.4611 d | 2559 | 1.01 | 6.447 | 3 | untested |
| 2.721908 d | 1042 | 0.751 | 6.045 | 21 | candidate |
| 12.90416 d | 1672 | 1.54 | 6.02 | 4 | unstable |
| 12.12719 d | 1156 | 2.37 | 5.809 | 6 | alias |
| 2.961142 d | 686.5 | 1.67 | 5.794 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-252 b subtracted; 2,235 points over 69.0389 d, white noise 270.5 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 4.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.54725 d | 7522 | 2.8 | 16.35 | 1 |  (1 transit with data) |
| 16.95319 d | 7768 | 1.86 | 15.09 | 1 | alias (1 transit with data) |
| 21.97234 d | 7275 | 1.72 | 13.58 | 1 | alias (1 transit with data) |
| 13.75409 d | 4267 | 2.79 | 12.94 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, -7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.0σ; odd/even depths differ by 9.7σ (7462 and 808 ppm): an eclipsing binary at 27.5082 d?) |
| 14.24758 d | 4127 | 1.82 | 11.75 | 2 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 3, -7.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

