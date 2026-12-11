# K2-251

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 156584871 | 1 | 2 min | 16,265 | 2459554 to 2459579 |
| K2 | ktwo228758778 | 1 | 29 min | 2,338 | 2457583 to 2457652 |

## K2-251 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| K2 | 5 | folded (SNR 7.38) | — | 0.05033 +0.03765 −0.02562 | 86.78 +2.14 −1.90 | 1.771 +0.939 −1.198 | 30.60 +0.74 −0.61 | 0.000 +1.998 −0.000 | 2534 +5207 −1923 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 7 transits folded at one period: T0 2457616.89783 ± 0.00176, P 9.3414810 ± 0.000947 d, 2880 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-251 b folded, K2](figures/K2-251_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-251 b subtracted; 16,220 points over 25.151 d, white noise 12590 ppm; periods 0.5 to 12.576 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.46235 d | 4806 | 0.616 | 5.672 | 15 | candidate |
| 11.68913 d | 11310 | 0.837 | 5.665 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 7.474722 d | 11060 | 0.853 | 5.601 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 5.18184 d | 9419 | 0.565 | 5.49 | 4 | candidate |
| 4.44383 d | 11020 | 0.272 | 5.48 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-251 b subtracted; 2,255 points over 69.039 d, white noise 638 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 4.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.9519 d | 4136 | 2.48 | 9.849 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 2, -5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (6276 and 143 ppm): an eclipsing binary at 35.9038 d?) |
| 25.57181 d | 4777 | 1.92 | 8.48 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.4σ (7860 and 1054 ppm): an eclipsing binary at 51.1436 d?) |
| 9.781602 d | 6043 | 1.18 | 8.165 | 1 |  (1 transit with data) |
| 11.9683 d | 2560 | 1.99 | 8.051 | 5 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 20.6) |
| 7.175997 d | 1983 | 2.32 | 7.208 | 6 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 19.0) |

![Periodogram, K2](figures/residual_k2.svg)

