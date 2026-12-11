# K2-223

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98594138 | 4 | 30 min, 2 min | 41,113 | 2458572 to 2460798 |
| K2 | ktwo228721452 | 1 | 29 min | 2,354 | 2457583 to 2457652 |

## K2-223 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 150 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| K2 | 92 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-223 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| K2 | 13 | not recovered (fold SNR 6.72) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.72; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-223 b, K2-223 c subtracted; 40,942 points over 2226.23 d, white noise 1542 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 5.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.99236 d | 1063 | 1.64 | 7.021 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 22.35932 d | 704.2 | 2.72 | 6.683 | 4 | alias |
| 0.6219219 d | 266.2 | 0.497 | 6.282 | 92 | candidate |
| 3.737887 d | 326.9 | 1.78 | 5.897 | 22 | candidate |
| 7.475739 d | 466.4 | 1.7 | 5.66 | 11 | candidate (one transit deviates (epoch 294, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-223 b, K2-223 c subtracted; 2,289 points over 69.039 d, white noise 90.08 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 7.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.55725 d | 2780 | 1.73 | 28.76 | 1 | residue (1 transit with data) |
| 15.80327 d | 2866 | 2.78 | 27.17 | 1 |  (1 transit with data) |
| 17.58468 d | 3506 | 0.783 | 26.65 | 0 | alias (0 transits with data) |
| 10.78001 d | 3350 | 0.85 | 23.19 | 0 | residue (0 transits with data) |
| 14.91858 d | 1407 | 1.35 | 22.6 | 2 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 2, -12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.0σ) |

![Periodogram, K2](figures/residual_k2.svg)

