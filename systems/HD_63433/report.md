# HD 63433

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130181866 | 7 | 2 min, 3 min | 97,512 | 2458843 to 2461063 |

## HD 63433 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 7.12) | — | 0.01800 +0.00140 −0.00137 | 88.96 +0.71 −0.61 | 0.297 +0.175 −0.202 | 16.40 +0.48 −0.51 | 3.209 +0.146 −0.202 | 324 +52 −48 | ok, 21 windows |

TESS: too shallow to time transit by transit; all 26 transits folded at one period: T0 2459954.20944 ± 0.00391, P 7.1081205 ± 0.0000433 d, 364 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 63433 b folded, TESS](figures/HD_63433_b_tess_fold.svg)

## HD 63433 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 8 | 10.9 | 0.03045 +0.00055 −0.00059 | 89.86 +0.09 −0.14 | 0.054 +0.056 −0.038 | 29.11 +0.56 −0.42 | 4.476 +0.069 −0.084 | 927 +34 −35 | ok, 8 windows |

**All missions on one line:** 8 times over 2.1 yr; T0 2459419.262547 ± 0.025800, P 20.54399741 ± 1.9e-3 d; χ²ᵣ 125.8, scatter 92.3 min (median error 10.9 min). Flags: excess scatter.

Period change (not significant): 1515000 ± 1500000 ms/yr (ΔBIC -125.4).

![O − C of HD 63433 c](figures/HD_63433_c_oc.svg)

![HD 63433 c folded, TESS](figures/HD_63433_c_tess_fold.svg)

## HD 63433 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | 19 | 15.5 | 0.02066 +0.00040 −0.00041 | 89.77 +0.16 −0.25 | 0.039 +0.044 −0.027 | 9.90 +0.14 −0.10 | 3.316 +0.034 −0.048 | 427 +17 −17 | ok, not converged, 19 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 19 times over 6.1 yr; T0 2459681.067570 ± 0.021000, P 4.20888551 ± 1.7e-4 d; χ²ᵣ 85.37, scatter 139.8 min (median error 15.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1339 ± 14100 ms/yr (ΔBIC 2.173).

![O − C of HD 63433 d](figures/HD_63433_d_oc.svg)

![HD 63433 d folded, TESS](figures/HD_63433_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 63433 b, HD 63433 c, HD 63433 d subtracted; 96,973 points over 2220.37 d, white noise 230.6 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 7.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.61926 d | 2283 | 3.4 | 11.75 | 2 | residue (single event: one transit carries 74% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (2919 and 1684 ppm): an eclipsing binary at 157.2385 d?) |
| 70.75716 d | 2272 | 3.45 | 11.7 | 2 | residue (single event: one transit carries 75% of the SNR²) |
| 88.44654 d | 2266 | 3.45 | 11.67 | 2 | residue (single event: one transit carries 75% of the SNR²) |
| 64.32476 d | 2265 | 3.46 | 11.67 | 2 | residue (single event: one transit carries 75% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (2906 and 1661 ppm): an eclipsing binary at 128.6495 d?) |
| 58.5814 d | 1258 | 3.75 | 10.11 | 4 | residue (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 19.1) |

![Periodogram, TESS](figures/residual_tess.svg)

