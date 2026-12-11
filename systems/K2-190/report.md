# K2-190

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212480208 | 2 | 29 min, 59 s | 99,990 | 2457217 to 2458247 |

## K2-190 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 15 | 15 | 7.55 | 0.01374 +0.00028 −0.00030 | 89.54 +0.31 −0.45 | 0.155 +0.140 −0.105 | 19.09 +0.53 −0.67 | 4.021 +0.095 −0.080 | 189 +8 −8 | ok, 15 windows |

**All missions on one line:** 15 times over 2.8 yr; T0 2457669.146711 ± 0.001420, P 10.09955152 ± 3.0e-5 d; χ²ᵣ 1.105, scatter 9.871 min (median error 7.55 min). No flag.

No period stands out in the O − C.

Period change (not significant): -63230 ± 44600 ms/yr (ΔBIC 0.4839).

![O − C of K2-190 b](figures/K2-190_b_oc.svg)

![K2-190 b folded, K2](figures/K2-190_b_k2_fold.svg)

## K2-190 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 7 | folded (SNR 12) | — | 0.01011 +0.00058 −0.00056 | 89.56 +0.29 −0.33 | 0.262 +0.177 −0.171 | 33.89 +2.14 −2.16 | 4.652 +0.300 −0.229 | 102 +12 −11 | ok, 7 windows |

K2: too shallow to time transit by transit; all 8 transits folded at one period: T0 2457724.85783 ± 0.00414, P 21.5722654 ± 0.000301 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-190 c folded, K2](figures/K2-190_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-190 b, K2-190 c subtracted; 99,633 points over 1029.09 d, white noise 148.4 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.99605 d | 158.9 | 1.65 | 7.052 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 23.82675 d | 62.52 | 3.91 | 5.797 | 7 | alias (single event: one transit carries 53% of the SNR²) |
| 22.64082 d | 41.24 | 7.62 | 5.794 | 7 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 8.5; odd/even depths differ by 5.3σ; odd/even depths differ by 5.0σ (74 and 2 ppm): an eclipsing binary at 45.2816 d?) |
| 8.288699 d | 70.71 | 0.941 | 5.76 | 9 | candidate (one transit deviates (epoch 118, 3.9σ; another planet's transit or a gap's edge?)) |
| 9.560143 d | 65.21 | 1.63 | 5.629 | 11 | unstable (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 100, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

