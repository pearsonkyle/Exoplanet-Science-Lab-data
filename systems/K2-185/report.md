# K2-185

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 337607207 | 5 | 2 min, 3 min | 64,209 | 2459500 to 2461062 |
| K2 | ktwo211611158 | 3 | 29 min, 59 s | 189,241 | 2457140 to 2458302 |

## K2-185 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 5.1) | — | — | — | — | — | — | — | not run |
| K2 | 20 | folded (SNR 13.3) | — | 0.01350 +0.00060 −0.00058 | 88.00 +0.16 −0.16 | 0.744 +0.034 −0.039 | 21.32 +0.82 −0.82 | 2.621 +0.110 −0.116 | 182 +17 −15 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.1; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 22 transits folded at one period: T0 2457718.02029 ± 0.00212, P 10.6162449 ± 0.0000672 d, 175 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-185 b folded, K2](figures/K2-185_b_k2_fold.svg)

## K2-185 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 6.72) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 5 | 3.96 | 0.02556 +0.00053 −0.00052 | 89.35 +0.05 −0.05 | 0.709 +0.029 −0.033 | 62.23 +2.35 −2.46 | 4.792 +0.096 −0.081 | 653 +28 −26 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 3.0 yr; T0 2457739.007367 ± 0.002220, P 52.71386094 ± 2.2e-4 d; χ²ᵣ 2.91, scatter 10.1 min (median error 3.96 min). No flag.

![O − C of K2-185 c](figures/K2-185_c_oc.svg)

![K2-185 c folded, K2](figures/K2-185_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-185 b, K2-185 c subtracted; 63,973 points over 1561.92 d, white noise 2660 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.43295 d | 2523 | 2.87 | 10.73 | 2 | untested (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 26, 4.1σ; another planet's transit or a gap's edge?)) |
| 54.25917 d | 2523 | 2.87 | 10.73 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 28, 4.1σ; another planet's transit or a gap's edge?)) |
| 52.38816 d | 2523 | 2.87 | 10.73 | 2 | residue (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 29, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.2σ (4172 and 1183 ppm): an eclipsing binary at 104.7763 d?) |
| 50.64189 d | 2523 | 2.87 | 10.73 | 2 | unstable (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 30, 4.1σ; another planet's transit or a gap's edge?)) |
| 49.00828 d | 2523 | 2.87 | 10.73 | 2 | unstable (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 31, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.2σ (4172 and 1183 ppm): an eclipsing binary at 98.0166 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-185 b, K2-185 c subtracted; 188,531 points over 1162.73 d, white noise 351 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.62338 d | 5747 | 1.77 | 95.62 | 1 | alias (1 transit with data; odd/even depths differ by 45.3σ (141 and 5738 ppm): an eclipsing binary at 137.2468 d?) |
| 94.80375 d | 5723 | 1.68 | 94.4 | 1 | alias (1 transit with data; odd/even depths differ by 49.9σ (123 and 5786 ppm): an eclipsing binary at 189.6075 d?) |
| 67.71377 d | 4724 | 1.63 | 85.29 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -35.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.5σ; odd/even depths differ by 50.1σ (5808 and 455 ppm): an eclipsing binary at 135.4275 d?; odd/even transits offset by 19.8 min (3.4σ): an eccentric eclipsing binary at 135.4275 d?) |
| 97.77196 d | 3813 | 1.84 | 78.51 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -44.2σ; another planet's transit or a gap's edge?)) |
| 48.92394 d | 2811 | 1.72 | 66.42 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 20, 49.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 68.4σ; odd/even depths differ by 71.2σ (301 and 5780 ppm): an eclipsing binary at 97.8479 d?) |

![Periodogram, K2](figures/residual_k2.svg)

