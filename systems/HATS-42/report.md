# HATS-42

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98283926 | 8 | 30 min, 2 min | 112,549 | 2458492 to 2461345 |

## HATS-42 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 79 | 75 | 4.53 | 0.09861 +0.00106 −0.00099 | 88.04 +1.31 −1.50 | 0.200 +0.142 −0.133 | 5.89 +0.11 −0.23 | 3.231 +0.031 −0.029 | 9725 +210 −194 | ok, 75 windows |

**All missions on one line:** 75 times over 7.8 yr; T0 2459956.922923 ± 0.000330, P 2.29210268 ± 9.0e-7 d; χ²ᵣ 0.9196, scatter 5.473 min (median error 4.53 min). No flag.

No period stands out in the O − C.

Period change (not significant): -115 ± 83.9 ms/yr (ΔBIC 2.442).

![O − C of HATS-42 b](figures/HATS-42_b_oc.svg)

![HATS-42 b folded, TESS](figures/HATS-42_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-42 b subtracted; 111,845 points over 2853.58 d, white noise 7299 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.3457 d | 4019 | 7.17 | 9.869 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 30, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.4σ (2041 and 7456 ppm): an eclipsing binary at 186.6914 d?) |
| 81.6765 d | 4186 | 6.6 | 9.806 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 34, 5.1σ; another planet's transit or a gap's edge?)) |
| 83.10527 d | 4888 | 6.6 | 9.534 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -4.4σ; another planet's transit or a gap's edge?)) |
| 60.1187 d | 4886 | 6.6 | 9.531 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (7797 and 1688 ppm): an eclipsing binary at 120.2374 d?) |
| 85.62361 d | 4885 | 6.6 | 9.53 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (7797 and 1688 ppm): an eclipsing binary at 171.2472 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

