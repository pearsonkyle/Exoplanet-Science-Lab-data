# K2-233

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo249622103 | 1 | 29 min | 3,628 | 2457989 to 2458077 |

## K2-233 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 33 | folded (SNR 10.4) | — | 0.02153 +0.00737 −0.00667 | 87.07 +2.10 −3.66 | 0.525 +0.660 −0.376 | 10.29 +0.07 −0.07 | 1.607 +0.239 −1.607 | 464 +372 −243 | ok, 1 window |

K2: too shallow to time transit by transit; all 35 transits folded at one period: T0 2458033.63549 ± 0.00142, P 2.4679956 ± 0.000138 d, 373 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-233 b folded, K2](figures/K2-233_b_k2_fold.svg)

## K2-233 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 10 | not recovered (fold SNR 4.22) | — | — | — | — | — | — | — | not run |

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.22; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-233 b, K2-233 c, K2-233 d subtracted; 3,474 points over 87.9181 d, white noise 70.04 ppm; periods 0.5 to 43.959 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.20501 d | 804.1 | 5.64 | 6.827 | 3 | residue (single event: one transit carries 52% of the SNR²) |
| 8.750158 d | 394.1 | 6.17 | 6.803 | 10 | candidate |
| 28.83465 d | 764.4 | 3.99 | 6.735 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 18.84116 d | 660.7 | 3.29 | 5.745 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?)) |
| 2.914741 d | 210.1 | 4.52 | 5.646 | 27 | alias (inconsistent depths: χ²/dof 2.7) |

![Periodogram, K2](figures/residual_k2.svg)

