# K2-195

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 178941218 | 2 | 2 min | 26,790 | 2459553 to 2460799 |
| K2 | ktwo212689874 | 2 | 29 min, 59 s | 99,714 | 2457218 to 2458247 |

## K2-195 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 5.09) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 9 | 4.84 | 0.02910 +0.00048 −0.00047 | 89.70 +0.20 −0.24 | 0.138 +0.105 −0.090 | 26.08 +0.39 −0.47 | 4.724 +0.055 −0.065 | 847 +28 −27 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.09; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 2.8 yr; T0 2457700.704821 ± 0.001770, P 15.85535690 ± 5.9e-5 d; χ²ᵣ 2.611, scatter 6.689 min (median error 4.84 min). No flag.

Period change (not significant): 10030 ± 87200 ms/yr (ΔBIC 2.163).

![O − C of K2-195 b](figures/K2-195_b_oc.svg)

![K2-195 b folded, K2](figures/K2-195_b_k2_fold.svg)

## K2-195 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| K2 | 5 | folded (SNR 14.1) | — | 0.01967 +0.00071 −0.00082 | 89.77 +0.16 −0.20 | 0.158 +0.132 −0.109 | 38.44 +0.86 −0.83 | 5.664 +0.140 −0.177 | 387 +28 −32 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 6 transits folded at one period: T0 2457726.82698 ± 0.00542, P 28.4576693 ± 0.00052 d, 431 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-195 c folded, K2](figures/K2-195_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-195 b, K2-195 c subtracted; 26,657 points over 1245.43 d, white noise 3652 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.72264 d | 1106 | 2.12 | 5.753 | 7 | alias |
| 4.524131 d | 1135 | 1.79 | 5.623 | 8 | candidate |
| 2.847877 d | 524.9 | 4.1 | 5.623 | 14 | candidate |
| 8.10202 d | 1763 | 1.34 | 5.568 | 5 | candidate |
| 5.254742 d | 1405 | 1.36 | 5.535 | 7 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-195 b, K2-195 c subtracted; 99,246 points over 1028.58 d, white noise 418.1 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.32193 d | 616.1 | 15 | 17.41 | 2 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 11, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 5.3σ (971 and 523 ppm): an eclipsing binary at 174.6439 d?) |
| 96.05412 d | 607.4 | 15 | 17.32 | 2 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 10, 4.7σ; another planet's transit or a gap's edge?)) |
| 80.0451 d | 607.4 | 15 | 17.32 | 2 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 12, 4.7σ; another planet's transit or a gap's edge?)) |
| 68.62409 d | 484.5 | 6.5 | 13.71 | 3 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 38.6; odd/even depths differ by 7.9σ; odd/even depths differ by 7.8σ (77 and 672 ppm): an eclipsing binary at 137.2482 d?) |
| 95.01407 d | 1057 | 1.69 | 12.18 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

