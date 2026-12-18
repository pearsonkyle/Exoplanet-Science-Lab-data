# EPIC 201170410

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38116202 | 3 | 2 min | 46,058 | 2459527 to 2460285 |
| K2 | ktwo201170410 | 1 | 29 min | 3,474 | 2456810 to 2456890 |

## EPIC 201170410.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| K2 | 11 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201170410.02 subtracted; 45,895 points over 758.876 d, white noise 47070 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.249399 d | 18980 | 0.178 | 6.208 | 52 | candidate |
| 0.6245614 d | 8305 | 0.392 | 5.717 | 105 | candidate |
| 5.662225 d | 18660 | 0.588 | 5.566 | 13 | candidate |
| 4.555876 d | 21730 | 0.364 | 5.521 | 15 | alias |
| 0.5872021 d | 12120 | 0.163 | 5.512 | 110 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201170410.02 subtracted; 3,418 points over 79.9293 d, white noise 1956 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.09. Listed: 33.60011 d (7869 ppm, SNR 11.09, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.41855 d | 11550 | 1.88 | 11.31 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 33.60011 d | 7869 | 3.94 | 11.09 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 36.00988 d | 12130 | 4.29 | 10.72 | 1 |  (1 transit with data) |
| 22.07704 d | 5708 | 3.43 | 9.789 | 3 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 5.9σ (2897 and 9832 ppm): an eclipsing binary at 44.1541 d?) |
| 7.565811 d | 5899 | 0.651 | 7.491 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

