# K2-294

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49709169 | 2 | 2 min | 24,734 | 2459448 to 2460828 |
| K2 | ktwo246078672 | 2 | 29 min | 3,700 | 2457738 to 2458384 |

## K2-294 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.91) | — | — | — | — | — | — | — | not run |
| K2 | 34 | folded (SNR 10.6) | — | 0.01232 +0.00096 −0.00092 | 86.59 +2.30 −2.40 | 0.382 +0.242 −0.256 | 6.25 +0.74 −0.48 | 2.757 +0.406 −0.370 | 152 +25 −22 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.91; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 39 transits folded at one period: T0 2458060.57237 ± 0.00179, P 2.5043885 ± 0.0000241 d, 169 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-294 b folded, K2](figures/K2-294_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-294 b subtracted; 24,606 points over 1380.41 d, white noise 3093 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.28269 d | 2425 | 1.51 | 7.727 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 12.09911 d | 2093 | 1.66 | 7.069 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 8.078224 d | 1876 | 1.3 | 6.885 | 5 | candidate (odd/even transits offset by 35.2 min (8.6σ): an eccentric eclipsing binary at 16.1564 d?) |
| 12.33739 d | 2456 | 3.54 | 6.404 | 2 | candidate (single event: one transit carries 97% of the SNR²) |
| 9.647433 d | 1707 | 1.49 | 6.203 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-294 b subtracted; 3,610 points over 645.721 d, white noise 109.6 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 11.7. Listed: 45.61928 d (1363 ppm, SNR 28.12, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.61928 d | 1363 | 5.56 | 28.12 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 42.57624 d | 1353 | 5.11 | 27.82 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 39.91367 d | 1395 | 3.97 | 26.63 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 50.55201 d | 1621 | 2.6 | 26.06 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 46.66339 d | 1608 | 2.6 | 26.02 | 2 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

