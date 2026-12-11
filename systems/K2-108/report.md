# K2-108

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27635334 | 5 | 2 min | 76,748 | 2459500 to 2460286 |
| K2 | ktwo211736671 | 2 | 29 min, 59 s | 74,325 | 2457140 to 2458302 |

## K2-108 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | folded (SNR 9.29) | — | 0.03012 +0.00191 −0.00187 | 84.42 +0.61 −0.55 | 0.692 +0.056 −0.067 | 7.12 +0.20 −0.20 | 3.910 +0.243 −0.252 | 907 +119 −109 | ok, 23 windows |
| K2 | 26 | 19 | 7.88 | 0.03357 +0.00045 −0.00053 | 84.10 +0.32 −0.34 | 0.730 +0.021 −0.022 | 7.10 +0.19 −0.19 | 3.749 +0.056 −0.049 | 1127 +30 −35 | ok, 19 windows |

TESS: too shallow to time transit by transit; all 28 transits folded at one period: T0 2459895.26817 ± 0.00426, P 4.7334182 ± 0.000089 d, 866 ppm in the fold.

**All missions on one line:** 19 times over 3.1 yr; T0 2458077.600015 ± 0.001140, P 4.73349808 ± 1.3e-5 d; χ²ᵣ 2.609, scatter 16.41 min (median error 7.88 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -14810 ± 23200 ms/yr (ΔBIC 1.878).

![O − C of K2-108 b](figures/K2-108_b_oc.svg)

![K2-108 b folded, TESS](figures/K2-108_b_tess_fold.svg)

![K2-108 b folded, K2](figures/K2-108_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-108 b subtracted; 76,460 points over 785.112 d, white noise 3512 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.13917 d | 8410 | 2.72 | 9.676 | 2 | candidate (single event: one transit carries 99% of the SNR²) |
| 30.65554 d | 3456 | 1.16 | 7.482 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 23, 5.3σ; another planet's transit or a gap's edge?)) |
| 37.44084 d | 2309 | 1.78 | 6.82 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 19, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (3537 and 930 ppm): an eclipsing binary at 74.8817 d?) |
| 13.88105 d | 1233 | 2.56 | 6.128 | 8 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 52, 6.8σ; another planet's transit or a gap's edge?)) |
| 11.64607 d | 1175 | 1.87 | 5.713 | 9 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 63, 6.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-108 b subtracted; 73,866 points over 1162.5 d, white noise 271.3 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 9.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.10208 d | 4646 | 3.55 | 26.95 | 2 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 13, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.9σ (3627 and 5223 ppm): an eclipsing binary at 172.2042 d?) |
| 74.6218 d | 4629 | 3.55 | 26.95 | 2 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 15, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.9σ (3628 and 5223 ppm): an eclipsing binary at 149.2436 d?) |
| 58.9127 d | 4731 | 3.5 | 26.94 | 2 | alias (single event: one transit carries 66% of the SNR²; odd/even depths differ by 5.0σ (3620 and 5242 ppm): an eclipsing binary at 117.8254 d?) |
| 65.84258 d | 4495 | 3.5 | 26.93 | 2 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.9σ (3624 and 5240 ppm): an eclipsing binary at 131.6852 d?) |
| 79.9532 d | 4681 | 3.86 | 26.29 | 2 | alias (single event: one transit carries 66% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

