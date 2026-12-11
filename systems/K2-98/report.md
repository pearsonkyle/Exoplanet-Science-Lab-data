# K2-98

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366410512 | 8 | 2 min, 3 min | 110,872 | 2458492 to 2461063 |
| K2 | ktwo211391664 | 2 | 29 min, 59 s | 73,021 | 2457140 to 2458302 |

## K2-98 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 12.7) | — | 0.03022 +0.00135 −0.00126 | 87.99 +0.73 −0.55 | 0.494 +0.103 −0.162 | 14.17 +0.84 −0.83 | 4.951 +0.236 −0.209 | 913 +84 −75 | ok, 15 windows |
| K2 | 10 | 7 | 5.65 | 0.02954 +0.00070 −0.00070 | 88.89 +0.73 −0.71 | 0.263 +0.145 −0.171 | 14.08 +0.51 −0.68 | 5.268 +0.099 −0.086 | 873 +42 −41 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2459781.53720 ± 0.00422, P 10.1366100 ± 0.0000577 d, 852 ppm in the fold.

**All missions on one line:** 7 times over 3.1 yr; T0 2457936.647316 ± 0.002130, P 10.13676770 ± 4.2e-5 d; χ²ᵣ 2.931, scatter 16.13 min (median error 5.65 min). No flag.

![O − C of K2-98 b](figures/K2-98_b_oc.svg)

![K2-98 b folded, TESS](figures/K2-98_b_tess_fold.svg)

![K2-98 b folded, K2](figures/K2-98_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-98 b subtracted; 110,481 points over 2571.31 d, white noise 2580 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.30814 d | 9942 | 0.81 | 22.53 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, 13.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.1σ; odd/even depths differ by 18.1σ (18611 and 2552 ppm): an eclipsing binary at 124.6163 d?) |
| 87.08553 d | 9965 | 0.835 | 22.17 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 13.1σ; another planet's transit or a gap's edge?)) |
| 65.31415 d | 9965 | 0.835 | 22.17 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 13.1σ; another planet's transit or a gap's edge?)) |
| 91.92142 d | 8658 | 0.998 | 21.88 | 2 | untested (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.0σ; odd/even depths differ by 19.0σ (1767 and 16891 ppm): an eclipsing binary at 183.8428 d?) |
| 85.35337 d | 8266 | 1.16 | 21.81 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 13.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-98 b subtracted; 72,373 points over 1162.3 d, white noise 276.6 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 8.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.24814 d | 5298 | 2.72 | 26.07 | 2 | alias (single event: one transit carries 73% of the SNR²; odd/even depths differ by 12.5σ (22 and 5591 ppm): an eclipsing binary at 124.4963 d?) |
| 65.90674 d | 5450 | 2.99 | 26.05 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 74.69631 d | 5152 | 5.37 | 24.72 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 48.71356 d | 5122 | 3.87 | 24.55 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 70.02749 d | 4582 | 3.52 | 23.54 | 3 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 1, -9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.0σ; odd/even depths differ by 10.1σ (14 and 5416 ppm): an eclipsing binary at 140.0550 d?) |

![Periodogram, K2](figures/residual_k2.svg)

