# K2-240

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 432247315 | 1 | 2 min | 12,448 | 2460775 to 2460800 |
| K2 | ktwo249801827 | 1 | 29 min | 3,678 | 2457990 to 2458077 |

## K2-240 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| K2 | 15 | folded (SNR 7.24) | — | 0.03794 +0.02609 −0.01160 | 88.20 +1.28 −3.20 | 0.666 +1.209 −0.467 | 21.55 +0.44 −0.42 | 1.709 +0.453 −1.709 | 1439 +2660 −746 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 15 transits folded at one period: T0 2458033.05283 ± 0.00248, P 6.0394335 ± 0.000595 d, 1110 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-240 b folded, K2](figures/K2-240_b_k2_fold.svg)

## K2-240 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.6) | — | — | — | — | — | — | — | not run |
| K2 | 4 | not recovered (fold SNR 4.81) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.6; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.81; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-240 b, K2-240 c subtracted; 12,378 points over 24.2299 d, white noise 3680 ppm; periods 0.5 to 11.639 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.996429 d | 1380 | 3.95 | 5.923 | 4 | candidate |
| 7.99201 d | 1712 | 3.3 | 5.858 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 4.275215 d | 1834 | 2.28 | 5.475 | 4 | candidate (single event: one transit carries 60% of the SNR²) |
| 11.42804 d | 1657 | 4.79 | 5.397 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 4.654914 d | 1749 | 1.83 | 5.381 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-240 b, K2-240 c subtracted; 3,548 points over 87.1621 d, white noise 247.9 ppm; periods 0.5 to 43.581 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.20953 d | 2436 | 6.24 | 12.36 | 3 | residue (single event: one transit carries 50% of the SNR²) |
| 26.88684 d | 2999 | 3.25 | 10.32 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 14.11544 d | 1774 | 2.82 | 10.15 | 6 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 13.0) |
| 12.80062 d | 1210 | 6.06 | 9.534 | 6 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 11.7; odd/even depths differ by 4.1σ) |
| 10.58848 d | 2503 | 0.762 | 9.26 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

