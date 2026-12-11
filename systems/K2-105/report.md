# K2-105

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 6892385 | 6 | 2 min, 3 min | 77,951 | 2459500 to 2461063 |
| K2 | ktwo211525389 | 2 | 29 min, 59 s | 73,728 | 2457140 to 2458302 |

## K2-105 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | folded (SNR 18.1) | — | 0.03449 +0.00097 −0.00111 | 89.46 +0.36 −0.43 | 0.178 +0.130 −0.119 | 18.67 +0.40 −0.56 | 3.437 +0.047 −0.058 | 1190 +68 −75 | ok, 14 windows |
| K2 | 14 | 11 | 2.88 | 0.03268 +0.00049 −0.00048 | 89.39 +0.40 −0.45 | 0.199 +0.137 −0.131 | 18.91 +0.34 −0.72 | 3.385 +0.035 −0.031 | 1068 +32 −31 | ok, 11 windows |

TESS: too shallow to time transit by transit; all 19 transits folded at one period: T0 2460281.18034 ± 0.00302, P 8.2669800 ± 0.0000554 d, 1100 ppm in the fold.

**All missions on one line:** 11 times over 3.1 yr; T0 2457842.418584 ± 0.001070, P 8.26698381 ± 1.7e-5 d; χ²ᵣ 3.226, scatter 11.6 min (median error 2.88 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 30750 ± 29200 ms/yr (ΔBIC -1.181).

![O − C of K2-105 b](figures/K2-105_b_oc.svg)

![K2-105 b folded, TESS](figures/K2-105_b_tess_fold.svg)

![K2-105 b folded, K2](figures/K2-105_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-105 b subtracted; 77,653 points over 1562.47 d, white noise 2003 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.374073 d | 517.4 | 0.674 | 5.87 | 33 | candidate |
| 6.73705 d | 900.2 | 0.6 | 5.868 | 12 | candidate |
| 2.808651 d | 494.7 | 0.633 | 5.866 | 38 | candidate |
| 3.845937 d | 318.8 | 1.97 | 5.792 | 30 | candidate |
| 6.152545 d | 699.8 | 0.601 | 5.545 | 18 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-105 b subtracted; 73,071 points over 1162.44 d, white noise 209.6 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 12.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.19854 d | 3552 | 1.37 | 36.93 | 2 | alias (single event: one transit carries 74% of the SNR²; odd/even depths differ by 4.8σ (3900 and 2938 ppm): an eclipsing binary at 56.3971 d?) |
| 21.90979 d | 2264 | 1.26 | 32.23 | 3 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 341.8; odd/even depths differ by 25.1σ; odd/even depths differ by 22.8σ (37 and 3405 ppm): an eclipsing binary at 43.8196 d?; secondary eclipse at phase 0.968, 67% of the transit's depth (SNR 20.1): a companion that bright is a star (eclipsing binary)) |
| 42.62847 d | 2566 | 3.19 | 31.34 | 2 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 26, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 9.5σ (1867 and 3428 ppm): an eclipsing binary at 85.2569 d?) |
| 14.36693 d | 1640 | 1.29 | 29.01 | 6 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 199.2; odd/even depths differ by 8.2σ; odd/even depths differ by 4.7σ (1956 and 1417 ppm): an eclipsing binary at 28.7339 d?; odd/even transits offset by -12.0 min (7.3σ): an eccentric eclipsing binary at 28.7339 d?) |
| 15.63208 d | 2423 | 1.22 | 27.4 | 3 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 8.1σ (3179 and 1755 ppm): an eclipsing binary at 31.2642 d?) |

![Periodogram, K2](figures/residual_k2.svg)

