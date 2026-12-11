# K2-72

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38337202 | 1 | 2 min | 9,653 | 2459448 to 2459471 |
| K2 | ktwo206209135 | 1 | 29 min | 2,989 | 2456977 to 2457046 |

## K2-72 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.91) | — | — | — | — | — | — | — | not run |
| K2 | 12 | folded (SNR 12.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.91; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 12 transits folded at one period: T0 2457010.38470 ± 0.001, P 5.5776509 ± 0.00028 d, 1360 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-72 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| K2 | 4 | not recovered (fold SNR 4.93) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.93; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-72 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 8.19) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 8 transits folded at one period: T0 2457008.06540 ± 0.000944, P 7.7626571 ± 0.000367 d, 1260 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-72 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 4.86 | 0.04040 +0.00165 −0.00156 | 89.72 +0.19 −0.23 | 0.331 +0.221 −0.224 | 70.47 +5.01 −7.35 | 2.487 +0.119 −0.107 | 1632 +136 −123 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457011.213045 ± 0.001940, P 24.15923070 ± 3.1e-3 d; χ²ᵣ 1.377, scatter 3.132 min (median error 4.86 min). No flag.

![O − C of K2-72 e](figures/K2-72_e_oc.svg)

![K2-72 e folded, K2](figures/K2-72_e_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-72 b, K2-72 c, K2-72 d, K2-72 e subtracted; 9,606 points over 22.9164 d, white noise 7009 ppm; periods 0.5 to 8.8697 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.15394 d | 5878 | 0.3 | 5.13 | 6 | candidate |
| 0.7189105 d | 4351 | 0.193 | 5.091 | 17 | candidate |
| 3.094266 d | 5600 | 0.371 | 4.975 | 5 | alias |
| 0.9600086 d | 3411 | 0.332 | 4.632 | 13 | candidate |
| 0.580709 d | 3423 | 0.212 | 4.496 | 19 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-72 b, K2-72 c, K2-72 d, K2-72 e subtracted; 2,906 points over 69.0796 d, white noise 291.6 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.17999 d | 2346 | 3.39 | 14.55 | 3 | unstable (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 1, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (1055 and 2964 ppm): an eclipsing binary at 46.3600 d?) |
| 11.58998 d | 1863 | 1.74 | 12.96 | 5 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 23.3; odd/even depths differ by 7.6σ; odd/even depths differ by 8.0σ (337 and 2654 ppm): an eclipsing binary at 23.1800 d?) |
| 16.1571 d | 2505 | 0.821 | 9.737 | 0 | unstable (0 transits with data) |
| 1.783769 d | 616.7 | 0.723 | 8.799 | 0 | threshold (0 transits with data) |
| 0.7765835 d | 8779 | 0.117 | 8.605 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

