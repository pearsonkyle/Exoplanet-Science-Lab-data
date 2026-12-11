# K2-381

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo217192839 | 1 | 29 min | 3,255 | 2457302 to 2457383 |

## K2-381 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 6 | not recovered (fold SNR 5.76) | — | — | — | — | — | — | — | not run |

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.76; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-381 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 5 | 5 | 7.98 | 0.07045 +0.01233 −0.00603 | 85.70 +0.19 −0.18 | 1.002 +0.015 −0.011 | 13.41 +0.54 −0.44 | 3.460 +0.166 −0.195 | 4963 +1889 −813 | ok, 5 windows |

K2 fit: rprs sits at the edge of its prior.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 5 times over 0.2 yr; T0 2457336.354345 ± 0.007140, P 16.03147143 ± 5.7e-3 d; χ²ᵣ 11.53, scatter 17.19 min (median error 7.98 min). Flags: excess scatter.

![O − C of K2-381 c](figures/K2-381_c_oc.svg)

![K2-381 c folded, K2](figures/K2-381_c_k2_fold.svg)

## K2-381 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 3 | 3 | 6.87 | 0.02266 +0.00153 −0.00130 | 89.41 +0.31 −0.28 | 0.556 +0.157 −0.262 | 53.66 +6.51 −7.54 | 3.275 +0.183 −0.178 | 514 +72 −57 | ok, 3 windows |

**All missions on one line:** 3 times over 0.1 yr; T0 2457334.723169 ± 0.005130, P 26.80576984 ± 7.0e-3 d; χ²ᵣ 3.75, scatter 7.312 min (median error 6.87 min). No flag.

![O − C of K2-381 d](figures/K2-381_d_oc.svg)

![K2-381 d folded, K2](figures/K2-381_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-381 b, K2-381 c, K2-381 d subtracted; 3,100 points over 81.1958 d, white noise 107.2 ppm; periods 0.5 to 40.598 d; the periodogram's noise floor is SNR 9.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.91418 d | 2506 | 3.62 | 44.26 | 1 | threshold (1 transit with data) |
| 26.36216 d | 2851 | 2.67 | 43.07 | 1 | residue (1 transit with data; odd/even depths differ by 22.9σ (154 and 2852 ppm): an eclipsing binary at 52.7243 d?) |
| 22.32144 d | 2855 | 1.77 | 37.51 | 1 | alias (1 transit with data) |
| 21.30115 d | 3264 | 2.44 | 35.64 | 1 | threshold (1 transit with data) |
| 20.37953 d | 3199 | 2.21 | 35.63 | 1 | threshold (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

