# K2-11

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301609547 | 3 | 2 min | 47,297 | 2459527 to 2460285 |
| K2 | ktwo201596316 | 1 | 29 min | 3,414 | 2456810 to 2456890 |

## K2-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.13) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 2 | 37.1 | 0.04161 +0.02373 −0.00906 | 86.26 +1.77 −1.00 | 0.970 +0.040 −0.101 | 14.85 +10.44 −2.69 | 7.615 +0.939 −1.011 | 1732 +2538 −672 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.13; 7.1 and above the same search at other phases are needed).

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** 2 times: too few for a line.

![K2-11 b folded, K2](figures/K2-11_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-11 b subtracted; 47,134 points over 758.922 d, white noise 5267 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.797105 d | 607.4 | 4.04 | 4.722 | 18 | candidate |
| 4.144341 d | 415.9 | 8.64 | 4.519 | 17 | alias |
| 4.23496 d | 718.7 | 2.78 | 4.515 | 17 | candidate |
| 4.864998 d | 752 | 3.36 | 4.511 | 13 | candidate |
| 1.873864 d | 302.8 | 6.77 | 4.208 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-11 b subtracted; 3,346 points over 79.9292 d, white noise 310 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 2.79. Listed: 22.07206 d (861.8 ppm, SNR 8.596, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.97392 d | 1132 | 3.6 | 8.615 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.4σ (298 and 2273 ppm): an eclipsing binary at 47.9478 d?) |
| 22.07206 d | 861.8 | 7.02 | 8.596 | 4 | threshold (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.8σ (494 and 1217 ppm): an eclipsing binary at 44.1441 d?) |
| 15.08383 d | 673.8 | 3.91 | 7.672 | 6 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 17.5) |
| 16.00806 d | 706.7 | 3.75 | 7.531 | 5 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 7.3σ; another planet's transit or a gap's edge?)) |
| 11.03859 d | 527.6 | 4.03 | 7.503 | 8 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 13.9; odd/even depths differ by 5.8σ; odd/even depths differ by 5.5σ (142 and 920 ppm): an eclipsing binary at 22.0772 d?) |

![Periodogram, K2](figures/residual_k2.svg)

