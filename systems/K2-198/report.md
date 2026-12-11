# K2-198

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 135043332 | 2 | 2 min | 26,724 | 2459553 to 2460799 |
| K2 | ktwo212768333 | 2 | 29 min, 59 s | 98,746 | 2457217 to 2458247 |

## K2-198 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | folded (SNR 7.91) | — | 0.06856 +0.00144 −0.00173 | 89.88 +0.08 −0.11 | 0.053 +0.048 −0.036 | 25.10 +0.42 −0.35 | 5.533 +0.077 −0.092 | 4701 +200 −234 | ok, 2 windows |
| K2 | 9 | 9 | 6.04 | 0.04865 +0.00088 −0.00092 | 88.88 +0.12 −0.11 | 0.665 +0.038 −0.044 | 34.15 +1.59 −1.36 | 3.088 +0.049 −0.044 | 2367 +87 −88 | ok, 9 windows |

TESS: too shallow to time transit by transit; all 3 transits folded at one period: T0 2460170.07787 ± 0.00268, P 17.0444235 ± 0.000127 d, 2860 ppm in the fold.

**All missions on one line:** 9 times over 2.8 yr; T0 2458141.928917 ± 0.001560, P 17.04284205 ± 9.7e-5 d; χ²ᵣ 5.982, scatter 21.42 min (median error 6.04 min). Flags: excess scatter.

Period change (not significant): 23050 ± 81100 ms/yr (ΔBIC 1.714).

![O − C of K2-198 b](figures/K2-198_b_oc.svg)

![K2-198 b folded, TESS](figures/K2-198_b_tess_fold.svg)

![K2-198 b folded, K2](figures/K2-198_b_k2_fold.svg)

## K2-198 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 8.34) | — | 0.03410 +0.05582 −0.00653 | 85.37 +0.53 −0.65 | 0.927 +0.111 −0.087 | 11.50 +0.53 −0.51 | 1.024 +0.299 −0.268 | 1163 +6922 −403 | ok, 10 windows |
| K2 | 43 | folded (SNR 9.75) | — | 0.63813 +0.12625 −0.25921 | 81.72 +1.22 −0.70 | 1.607 +0.129 −0.261 | 11.08 +0.43 −0.39 | 0.725 +0.056 −0.066 | 407206 +177070 −263625 | ok, 20 windows |

TESS: too shallow to time transit by transit; all 15 transits folded at one period: T0 2460174.83058 ± 0.00246, P 3.3596928 ± 0.000023 d, 881 ppm in the fold.

K2: too shallow to time transit by transit; all 45 transits folded at one period: T0 2457732.40755 ± 0.0011, P 3.3595904 ± 0.0000124 d, 357 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-198 c folded, TESS](figures/K2-198_c_tess_fold.svg)

![K2-198 c folded, K2](figures/K2-198_c_k2_fold.svg)

## K2-198 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| K2 | 20 | folded (SNR 15.4) | — | 0.02483 +0.00102 −0.00098 | 89.32 +0.45 −0.44 | 0.237 +0.139 −0.156 | 19.63 +0.63 −0.73 | 2.875 +0.083 −0.084 | 616 +52 −48 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 20 transits folded at one period: T0 2457735.08433 ± 0.00213, P 7.4500372 ± 0.0000535 d, 786 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-198 d folded, K2](figures/K2-198_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-198 b, K2-198 c, K2-198 d subtracted; 26,533 points over 1245.65 d, white noise 1428 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.49262 d | 2365 | 2.77 | 8.15 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 16.65921 d | 1846 | 3.92 | 8.023 | 3 | residue (odd/even depths differ by 3.6σ (4628 and 1619 ppm): an eclipsing binary at 33.3184 d?) |
| 3.910454 d | 1074 | 1.27 | 7.976 | 10 | candidate (inconsistent depths: χ²/dof 8.6) |
| 7.40296 d | 1111 | 5.28 | 7.878 | 5 | residue (single event: one transit carries 52% of the SNR²) |
| 2.815113 d | 801 | 1.8 | 7.832 | 13 | alias (inconsistent depths: χ²/dof 6.3; odd/even depths differ by 4.0σ; odd/even depths differ by 3.7σ (1259 and 506 ppm): an eclipsing binary at 5.6302 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-198 b, K2-198 c, K2-198 d subtracted; 98,144 points over 1029.09 d, white noise 133.3 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.53828 d | 2164 | 5.73 | 18.4 | 2 | residue (single event: one transit carries 91% of the SNR²) |
| 82.07505 d | 2170 | 5.73 | 18.4 | 2 | residue (single event: one transit carries 91% of the SNR²) |
| 70.35004 d | 2170 | 5.73 | 18.4 | 2 | residue (single event: one transit carries 91% of the SNR²) |
| 75.76344 d | 2162 | 5.73 | 18.38 | 2 | residue (single event: one transit carries 91% of the SNR²) |
| 87.37049 d | 2156 | 5.73 | 18.27 | 2 | residue (single event: one transit carries 93% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

