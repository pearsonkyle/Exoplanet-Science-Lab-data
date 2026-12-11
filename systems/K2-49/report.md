# K2-49

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 325335564 | 2 | 2 min | 31,522 | 2459553 to 2460286 |
| K2 | ktwo201690311 | 1 | 29 min | 3,396 | 2456811 to 2456890 |

## K2-49 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.13) | — | — | — | — | — | — | — | not run |
| K2 | 26 | folded (SNR 9.89) | — | 0.03281 +0.01413 −0.00698 | 87.75 +1.57 −2.88 | 0.502 +0.728 −0.348 | 12.73 +3.74 −2.38 | 1.433 +0.437 −1.433 | 1077 +1127 −410 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.13; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 28 transits folded at one period: T0 2456851.58411 ± 0.00166, P 2.7705220 ± 0.0002 d, 1780 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-49 b folded, K2](figures/K2-49_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-49 b subtracted; 31,392 points over 732.525 d, white noise 23680 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.29722 d | 10140 | 0.916 | 6.204 | 10 | candidate |
| 1.360624 d | 7849 | 0.378 | 5.62 | 33 | candidate |
| 3.192525 d | 12450 | 0.381 | 5.597 | 13 | candidate |
| 0.9894834 d | 5422 | 0.556 | 5.484 | 45 | candidate |
| 1.852102 d | 10820 | 0.247 | 5.448 | 25 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-49 b subtracted; 3,327 points over 79.6841 d, white noise 1028 ppm; periods 0.5 to 39.842 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.86689 d | 2926 | 4.37 | 10.48 | 4 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 3, -3.8σ; another planet's transit or a gap's edge?); odd/even transits offset by 93.7 min (4.2σ): an eccentric eclipsing binary at 33.7338 d?) |
| 21.86513 d | 3706 | 3.81 | 10.29 | 3 | threshold (single event: one transit carries 66% of the SNR²) |
| 5.88907 d | 1559 | 4.68 | 10.08 | 12 | candidate (one transit deviates (epoch 3, 4.9σ; another planet's transit or a gap's edge?)) |
| 23.16458 d | 6245 | 0.792 | 9.67 | 0 |  (0 transits with data) |
| 8.429075 d | 3000 | 1.72 | 9.145 | 5 | candidate (odd/even depths differ by 4.0σ) |

![Periodogram, K2](figures/residual_k2.svg)

