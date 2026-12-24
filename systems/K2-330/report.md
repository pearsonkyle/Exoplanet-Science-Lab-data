# K2-330

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366484980 | 8 | 2 min, 3 min | 111,569 | 2458492 to 2461063 |
| K2 | ktwo211401787 | 2 | 29 min, 59 s | 76,587 | 2457140 to 2458302 |

## K2-330 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | folded (SNR 14.5) | — | 0.01710 +0.00055 −0.00055 | 87.84 +0.15 −0.13 | 0.651 +0.033 −0.036 | 17.28 +0.39 −0.33 | 4.761 +0.137 −0.156 | 293 +19 −19 | ok, 14 windows |
| K2 | 9 | 9 | 5.92 | 0.01868 +0.00024 −0.00024 | 87.74 +0.12 −0.10 | 0.680 +0.018 −0.021 | 17.27 +0.39 −0.33 | 4.618 +0.051 −0.047 | 349 +9 −9 | ok, 9 windows |

TESS: too shallow to time transit by transit; all 17 transits folded at one period: T0 2459782.06723 ± 0.00406, P 13.7750911 ± 0.0000754 d, 252 ppm in the fold.

**All missions on one line:** 9 times over 3.1 yr; T0 2458005.099114 ± 0.001710, P 13.77486082 ± 4.9e-5 d; χ²ᵣ 2.949, scatter 9.17 min (median error 5.92 min). No flag.

Period change (not significant): 92060 ± 100000 ms/yr (ΔBIC -0.2971).

![O − C of K2-330 b](figures/K2-330_b_oc.svg)

![K2-330 b folded, TESS](figures/K2-330_b_tess_fold.svg)

![K2-330 b folded, K2](figures/K2-330_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-330 b subtracted; 111,144 points over 2571.31 d, white noise 651.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 49.3. Listed: 63.36196 d (6136 ppm, SNR 68.54, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.36196 d | 6136 | 4.23 | 68.54 | 2 | threshold (single event: one transit carries 100% of the SNR²; odd/even depths differ by 44.2σ (364 and 5677 ppm): an eclipsing binary at 126.7239 d?) |
| 73.6063 d | 2713 | 3.28 | 48.37 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 34, 33.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 45.8σ; odd/even depths differ by 47.4σ (327 and 5826 ppm): an eclipsing binary at 147.2126 d?) |
| 97.56244 d | 2785 | 3.03 | 47.74 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 26, 33.2σ; another planet's transit or a gap's edge?)) |
| 83.38833 d | 2633 | 3.3 | 47.45 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 30, 34.1σ; another planet's transit or a gap's edge?)) |
| 93.81187 d | 2635 | 3.3 | 47.44 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, 34.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-330 b subtracted; 76,343 points over 1162.73 d, white noise 80.1 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.11468 d | 230.1 | 2.31 | 11.02 | 2 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 73.84037 d | 230.1 | 2.31 | 11.02 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (189 and 397 ppm): an eclipsing binary at 147.6807 d?) |
| 69.22535 d | 230.1 | 2.31 | 11.02 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 65.15327 d | 230.1 | 2.31 | 11.02 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (189 and 397 ppm): an eclipsing binary at 130.3065 d?) |
| 61.53364 d | 230.1 | 2.31 | 11.02 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)
