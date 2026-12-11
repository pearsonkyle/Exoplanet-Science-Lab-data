# K2-270

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293375721 | 4 | 2 min | 62,656 | 2459500 to 2460286 |
| K2 | ktwo211529065 | 3 | 29 min, 59 s | 187,783 | 2457140 to 2458302 |

## K2-270 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| K2 | 130 | folded (SNR 14.9) | — | 0.01255 +0.00089 −0.00088 | 87.10 +1.58 −1.25 | 0.350 +0.149 −0.190 | 6.92 +0.11 −0.09 | 1.623 +0.083 −0.112 | 157 +23 −21 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 135 transits folded at one period: T0 2457721.27484 ± 0.00126, P 1.5436424 ± 0.00000578 d, 252 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-270 b folded, K2](figures/K2-270_b_k2_fold.svg)

## K2-270 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 8.42) | — | 0.03489 +0.00284 −0.00328 | 89.50 +0.34 −0.47 | 0.122 +0.113 −0.082 | 13.81 +0.21 −0.21 | 2.494 +0.046 −0.053 | 1218 +206 −218 | ok, 22 windows |
| K2 | 46 | 37 | 2.67 | 0.04085 +0.00043 −0.00036 | 86.81 +0.08 −0.09 | 0.776 +0.010 −0.010 | 13.95 +0.19 −0.22 | 1.677 +0.020 −0.019 | 1669 +35 −29 | ok, 37 windows |

TESS: too shallow to time transit by transit; all 25 transits folded at one period: T0 2459892.86066 ± 0.00183, P 4.3998528 ± 0.0000356 d, 1930 ppm in the fold.

**All missions on one line:** 37 times over 3.2 yr; T0 2458000.939156 ± 0.000297, P 4.39980320 ± 3.0e-6 d; χ²ᵣ 1.675, scatter 3.926 min (median error 2.67 min). No flag.

No period stands out in the O − C.

Period change (not significant): -369.8 ± 1200 ms/yr (ΔBIC 3.453).

![O − C of K2-270 c](figures/K2-270_c_oc.svg)

![K2-270 c folded, TESS](figures/K2-270_c_tess_fold.svg)

![K2-270 c folded, K2](figures/K2-270_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-270 b, K2-270 c subtracted; 62,454 points over 785.169 d, white noise 6178 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.43276 d | 5295 | 1.91 | 8.353 | 2 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (3313 and 8410 ppm): an eclipsing binary at 114.8655 d?) |
| 29.92438 d | 4825 | 1.53 | 8.314 | 3 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 39.12967 d | 5391 | 1.97 | 8.265 | 2 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (3133 and 8233 ppm): an eclipsing binary at 78.2593 d?) |
| 14.45357 d | 3323 | 1.98 | 8.019 | 5 | residue (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?)) |
| 32.42768 d | 3728 | 2.17 | 7.679 | 3 | residue (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-270 b, K2-270 c subtracted; 186,716 points over 1162.73 d, white noise 699.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 36.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.71332 d | 68460 | 1.5 | 283.4 | 1 | threshold (1 transit with data; odd/even depths differ by 93.7σ (69137 and 6564 ppm): an eclipsing binary at 135.4266 d?; odd/even transits offset by 12.5 min (15.0σ): an eccentric eclipsing binary at 135.4266 d?) |
| 94.80203 d | 68890 | 1.51 | 283.3 | 1 | alias (1 transit with data; odd/even depths differ by 63.1σ (158 and 69087 ppm): an eclipsing binary at 189.6041 d?) |
| 68.62189 d | 67820 | 1.78 | 272 | 1 | alias (1 transit with data; odd/even depths differ by 147.3σ (577 and 68253 ppm): an eclipsing binary at 137.2438 d?) |
| 69.9261 d | 59030 | 1.4 | 265 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -103.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 113.1σ; odd/even depths differ by 105.3σ (2129 and 69727 ppm): an eclipsing binary at 139.8522 d?) |
| 97.69831 d | 65890 | 1.7 | 239.3 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -52.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 54.0σ; odd/even depths differ by 198.1σ (456 and 68275 ppm): an eclipsing binary at 195.3966 d?) |

![Periodogram, K2](figures/residual_k2.svg)

