# K2-114

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366576758 | 5 | 2 min | 78,276 | 2458492 to 2460286 |
| K2 | ktwo211418729 | 2 | 29 min, 59 s | 75,626 | 2457140 to 2458302 |

## K2-114 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 9 | 5.49 | 0.12017 +0.00298 −0.00311 | 89.08 +0.23 −0.18 | 0.414 +0.072 −0.098 | 24.45 +0.79 −0.64 | 3.928 +0.069 −0.079 | 14441 +724 −737 | ok, 9 windows |
| K2 | 11 | 10 | 1.15 | 0.11698 +0.00148 −0.00179 | 89.13 +0.18 −0.15 | 0.393 +0.057 −0.072 | 24.37 +0.64 −0.61 | 3.964 +0.029 −0.030 | 13685 +349 −416 | ok, 10 windows |

**All missions on one line:** 19 times over 8.6 yr; T0 2457937.689059 ± 0.000294, P 11.39093549 ± 5.5e-6 d; χ²ᵣ 1.406, scatter 4.017 min (median error 3.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): 696.5 ± 376 ms/yr (ΔBIC -1.89).

![O − C of K2-114 b](figures/K2-114_b_oc.svg)

![K2-114 b folded, TESS](figures/K2-114_b_tess_fold.svg)

![K2-114 b folded, K2](figures/K2-114_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-114 b subtracted; 78,029 points over 1793.91 d, white noise 11840 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.151481 d | 3657 | 0.637 | 5.993 | 25 | candidate |
| 3.060982 d | 3236 | 0.452 | 5.236 | 35 | candidate |
| 22.77176 d | 4353 | 1.63 | 5.177 | 5 | residue (single event: one transit carries 72% of the SNR²) |
| 9.183209 d | 3564 | 1.11 | 5.07 | 11 | unstable |
| 10.52815 d | 4140 | 0.869 | 4.956 | 10 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-114 b subtracted; 75,253 points over 1162.36 d, white noise 591.3 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 15.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.43492 d | 11310 | 2.81 | 55.91 | 2 | untested (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.9σ; odd/even depths differ by 32.9σ (5378 and 18887 ppm): an eclipsing binary at 166.8698 d?; odd/even transits offset by 15.1 min (5.7σ): an eccentric eclipsing binary at 166.8698 d?) |
| 34.33323 d | 7671 | 3.36 | 41.37 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 33.5σ; another planet's transit or a gap's edge?)) |
| 14.08639 d | 3830 | 2.78 | 39.27 | 9 | unstable (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 529.8; odd/even depths differ by 5.9σ; odd/even depths differ by 5.7σ (3345 and 4461 ppm): an eclipsing binary at 28.1728 d?; odd/even transits offset by 14.8 min (7.4σ): an eccentric eclipsing binary at 28.1728 d?) |
| 20.93929 d | 8006 | 1.81 | 36.61 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 33.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 43.8σ; odd/even depths differ by 43.6σ (19093 and -191 ppm): an eclipsing binary at 41.8786 d?) |
| 28.45445 d | 6002 | 2.26 | 35.61 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 43.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.5σ; odd/even depths differ by 34.1σ (10906 and 203 ppm): an eclipsing binary at 56.9089 d?) |

![Periodogram, K2](figures/residual_k2.svg)

