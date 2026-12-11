# K2-271

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 60286662 | 5 | 2 min | 76,799 | 2459500 to 2460286 |
| K2 | ktwo211713099 | 2 | 29 min, 59 s | 74,579 | 2457140 to 2458302 |

## K2-271 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | folded (SNR 14.3) | — | 0.06793 +0.00283 −0.00274 | 87.80 +0.24 −0.22 | 0.646 +0.044 −0.055 | 16.79 +0.56 −0.60 | 3.321 +0.122 −0.110 | 4615 +392 −364 | ok, 12 windows |
| K2 | 14 | 13 | 3.58 | 0.07001 +0.00086 −0.00102 | 87.91 +0.18 −0.17 | 0.619 +0.032 −0.039 | 16.95 +0.54 −0.52 | 3.373 +0.043 −0.042 | 4902 +121 −142 | ok, 13 windows |

TESS: too shallow to time transit by transit; all 17 transits folded at one period: T0 2459889.65767 ± 0.00274, P 8.5623059 ± 0.000103 d, 4170 ppm in the fold.

**All missions on one line:** 13 times over 3.2 yr; T0 2457894.634802 ± 0.000874, P 8.56234661 ± 1.4e-5 d; χ²ᵣ 2.219, scatter 6.985 min (median error 3.58 min). No flag.

No period stands out in the O − C.

Period change (not significant): 34220 ± 24100 ms/yr (ΔBIC -1.904).

![O − C of K2-271 b](figures/K2-271_b_oc.svg)

![K2-271 b folded, TESS](figures/K2-271_b_tess_fold.svg)

![K2-271 b folded, K2](figures/K2-271_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-271 b subtracted; 76,521 points over 785.113 d, white noise 7919 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.781226 d | 2664 | 1.22 | 6.219 | 13 | unstable (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 94, 5.5σ; another planet's transit or a gap's edge?)) |
| 32.89511 d | 6297 | 0.714 | 6.206 | 4 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 22, 3.7σ; another planet's transit or a gap's edge?)) |
| 6.863936 d | 2102 | 1.55 | 6.037 | 15 | candidate |
| 4.891265 d | 1956 | 1.23 | 5.923 | 21 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 150, 5.7σ; another planet's transit or a gap's edge?)) |
| 30.72274 d | 5156 | 1.17 | 5.563 | 3 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 23, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-271 b subtracted; 74,035 points over 1162.3 d, white noise 667.4 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 11.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.13183 d | 9650 | 2.43 | 33.66 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, -8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 14.0σ (12122 and 4886 ppm): an eclipsing binary at 132.2637 d?; secondary eclipse at phase 0.989, 76% of the transit's depth (SNR 28.2): a companion that bright is a star (eclipsing binary)) |
| 74.94941 d | 9648 | 2.43 | 33.66 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, -8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 14.0σ (12121 and 4883 ppm): an eclipsing binary at 149.8988 d?; secondary eclipse at phase 0.990, 75% of the transit's depth (SNR 28.1): a companion that bright is a star (eclipsing binary)) |
| 59.17059 d | 9651 | 2.43 | 33.66 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, -8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 13.9σ (12122 and 4887 ppm): an eclipsing binary at 118.3412 d?; secondary eclipse at phase 0.988, 70% of the transit's depth (SNR 27.1): a companion that bright is a star (eclipsing binary)) |
| 53.53529 d | 9651 | 2.43 | 33.66 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, -8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 14.0σ (12122 and 4886 ppm): an eclipsing binary at 107.0706 d?; secondary eclipse at phase 0.987, 75% of the transit's depth (SNR 28.0): a companion that bright is a star (eclipsing binary)) |
| 70.26507 d | 9618 | 2.43 | 33.59 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, -8.9σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.990, 70% of the transit's depth (SNR 25.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, K2](figures/residual_k2.svg)

