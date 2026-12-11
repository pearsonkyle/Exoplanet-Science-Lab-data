# K2-17

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 291090078 | 2 | 2 min | 31,727 | 2459553 to 2460286 |
| K2 | ktwo201855371 | 1 | 29 min | 3,306 | 2456810 to 2456890 |

## K2-17 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| K2 | 5 | folded (SNR 8.02) | — | 0.03679 +0.00290 −0.00287 | 89.13 +0.29 −0.16 | 0.597 +0.093 −0.196 | 39.20 +1.69 −1.54 | 2.966 +0.342 −0.232 | 1354 +222 −203 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 5 transits folded at one period: T0 2456853.88553 ± 0.00311, P 17.9656638 ± 0.00242 d, 1170 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-17 b folded, K2](figures/K2-17_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-17 b subtracted; 31,612 points over 732.514 d, white noise 4100 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.111105 d | 2945 | 0.67 | 7.458 | 7 | candidate |
| 6.566948 d | 3114 | 0.621 | 6.481 | 5 | candidate |
| 3.055559 d | 1867 | 0.489 | 5.966 | 15 | alias (odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (692 and 3300 ppm): an eclipsing binary at 6.1111 d?) |
| 0.6438475 d | 965.9 | 0.38 | 5.928 | 69 | candidate |
| 6.018954 d | 1716 | 1.04 | 5.907 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-17 b subtracted; 3,198 points over 79.9089 d, white noise 209.8 ppm; periods 0.5 to 39.954 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.64904 d | 3712 | 0.953 | 17.15 | 0 | threshold (0 transits with data) |
| 29.71453 d | 4927 | 0.884 | 15 | 0 |  (0 transits with data) |
| 35.34764 d | 3941 | 1.98 | 14.64 | 1 | threshold (1 transit with data) |
| 11.32436 d | 2414 | 0.754 | 14.27 | 0 | threshold (0 transits with data) |
| 15.10533 d | 1822 | 1.31 | 12.64 | 3 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 2, -8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (1398 and 2281 ppm): an eclipsing binary at 30.2107 d?) |

![Periodogram, K2](figures/residual_k2.svg)

