# HD 28109

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 29781292 | 44 | 2 min | 735,988 | 2458325 to 2461046 |

## HD 28109 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 18.2) | — | 0.01777 +0.00092 −0.00091 | 87.91 +0.08 −0.09 | 0.928 +0.008 −0.008 | 25.43 +0.89 −0.82 | 2.878 +0.107 −0.103 | 316 +33 −31 | ok, 42 windows |

TESS: too shallow to time transit by transit; all 59 transits folded at one period: T0 2459695.38277 ± 0.00231, P 22.8910192 ± 0.0000674 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 28109 b folded, TESS](figures/HD_28109_b_tess_fold.svg)

## HD 28109 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 20 | 5.75 | 0.02652 +0.00029 −0.00032 | 89.60 +0.19 −0.15 | 0.320 +0.102 −0.148 | 46.21 +1.69 −1.93 | 9.010 +0.057 −0.062 | 703 +15 −17 | ok, not converged, 20 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 20 times over 7.4 yr; T0 2459457.223649 ± 0.018000, P 55.99569647 ± 1.1e-3 d; χ²ᵣ 394.9, scatter 114.2 min (median error 5.75 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -427700 ± 101000 ms/yr (ΔBIC -7083).

![O − C of HD 28109 c](figures/HD_28109_c_oc.svg)

![HD 28109 c folded, TESS](figures/HD_28109_c_tess_fold.svg)

## HD 28109 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 7 | 13.4 | 0.02012 +0.00044 −0.00043 | 89.74 +0.15 −0.11 | 0.281 +0.108 −0.163 | 61.29 +1.86 −1.99 | 10.323 +0.220 −0.192 | 405 +18 −17 | ok, 7 windows |

**All missions on one line:** 7 times over 6.5 yr; T0 2458777.004432 ± 0.056100, P 84.28183279 ± 8.5e-3 d; χ²ᵣ 263.9, scatter 253.8 min (median error 13.4 min). Flags: excess scatter.

![O − C of HD 28109 d](figures/HD_28109_d_oc.svg)

![HD 28109 d folded, TESS](figures/HD_28109_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 28109 b, HD 28109 c, HD 28109 d, TOI-282.02 subtracted; 729,758 points over 2720.54 d, white noise 586.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.85665 d | 123.1 | 6.39 | 7.703 | 11 | unstable (inconsistent depths: χ²/dof 8.1) |
| 67.16331 d | 116.7 | 4.81 | 7.435 | 14 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 12.0) |
| 29.95316 d | 87.43 | 2.26 | 5.972 | 35 | candidate (inconsistent depths: χ²/dof 2.8) |
| 80.90041 d | 110.2 | 3.78 | 5.805 | 12 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 33, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (164 and 38 ppm): an eclipsing binary at 161.8008 d?) |
| 27.03783 d | 63.93 | 3.87 | 5.53 | 34 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 96, 8.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

