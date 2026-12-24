# K2-188

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175236511 | 6 | 2 min, 3 min | 78,820 | 2459500 to 2461063 |
| K2 | ktwo212164470 | 3 | 29 min, 59 s | 116,938 | 2457140 to 2458302 |

## K2-188 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| K2 | 117 | folded (SNR 11.9) | — | 0.01157 +0.00040 −0.00041 | 88.92 +0.76 −1.11 | 0.095 +0.096 −0.066 | 5.04 +0.11 −0.10 | 2.666 +0.054 −0.060 | 134 +9 −9 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 119 transits folded at one period: T0 2457720.83023 ± 0.00214, P 1.7428176 ± 0.0000111 d, 108 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-188 b folded, K2](figures/K2-188_b_k2_fold.svg)

## K2-188 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| K2 | 26 | 20 | 9.47 | 0.02251 +0.00049 −0.00054 | 88.21 +0.31 −0.29 | 0.446 +0.059 −0.070 | 14.25 +0.39 −0.41 | 3.854 +0.083 −0.077 | 507 +22 −24 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.2 yr; T0 2457824.258938 ± 0.003510, P 7.80927869 ± 5.4e-5 d; χ²ᵣ 6.873, scatter 40.54 min (median error 9.47 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -14310 ± 33400 ms/yr (ΔBIC 1.738).

![O − C of K2-188 c](figures/K2-188_c_oc.svg)

![K2-188 c folded, K2](figures/K2-188_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-188 b, K2-188 c subtracted; 78,518 points over 1562.58 d, white noise 3541 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.0782 d | 1847 | 5.83 | 8.635 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 43.48832 d | 1870 | 5.36 | 8.203 | 3 | alias (single event: one transit carries 81% of the SNR²) |
| 51.63899 d | 1745 | 5.36 | 7.966 | 3 | alias (single event: one transit carries 82% of the SNR²) |
| 53.2514 d | 2286 | 2.12 | 7.591 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 6.288169 d | 897.9 | 1.3 | 5.836 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-188 b, K2-188 c subtracted; 115,833 points over 1162.36 d, white noise 120.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.12525 d | 2680 | 6.27 | 85.99 | 5 | candidate (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 549.8; odd/even depths differ by 4.0σ; odd/even transits offset by 64.9 min (7.5σ): an eccentric eclipsing binary at 66.2505 d?; secondary eclipse at phase 0.012, 36% of the transit's depth (SNR 37.6): a companion that bright is a star (eclipsing binary)) |
| 66.87334 d | 2955 | 13.5 | 83.65 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, -25.1σ; another planet's transit or a gap's edge?)) |
| 55.69487 d | 2735 | 13.8 | 82.98 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 20, -26.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.9σ; odd/even depths differ by 28.5σ (3211 and 809 ppm): an eclipsing binary at 111.3897 d?; secondary eclipse at phase 0.403, 30% of the transit's depth (SNR 38.0): a companion that bright is a star (eclipsing binary)) |
| 82.78862 d | 2819 | 13.4 | 81.88 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -28.5σ; another planet's transit or a gap's edge?)) |
| 87.35633 d | 2766 | 13.6 | 81.11 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -30.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.3σ; odd/even depths differ by 48.4σ (3216 and 43 ppm): an eclipsing binary at 174.7127 d?) |

![Periodogram, K2](figures/residual_k2.svg)
