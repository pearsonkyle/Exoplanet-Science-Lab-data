# HD 109833

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360630575 | 5 | 30 min, 2 min | 57,148 | 2458599 to 2461100 |

## HD 109833 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 12 | 6.04 | 0.02591 +0.00062 −0.00060 | 88.01 +0.22 −0.21 | 0.660 +0.040 −0.047 | 19.01 +0.86 −0.78 | 2.904 +0.059 −0.060 | 671 +32 −31 | ok, 12 windows |

**All missions on one line:** 12 times over 6.8 yr; T0 2460010.415872 ± 0.000919, P 9.18849519 ± 8.8e-6 d; χ²ᵣ 0.4471, scatter 3.541 min (median error 6.04 min). No flag.

No period stands out in the O − C.

Period change (not significant): -558.2 ± 1060 ms/yr (ΔBIC 2.207).

![O − C of HD 109833 b](figures/HD_109833_b_oc.svg)

![HD 109833 b folded, TESS](figures/HD_109833_b_tess_fold.svg)

## HD 109833 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.35) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.35; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 109833 b, HD 109833 c subtracted; 56,912 points over 2500.77 d, white noise 571.6 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.90506 d | 1175 | 7.84 | 9.233 | 3 | candidate |
| 87.38878 d | 1496 | 6.1 | 9.151 | 2 | untested (single event: one transit carries 54% of the SNR²) |
| 31.56181 d | 1086 | 6.63 | 7.573 | 4 | candidate |
| 38.05027 d | 845.8 | 4.36 | 6.318 | 4 | alias (one transit deviates (epoch 20, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (1373 and 181 ppm): an eclipsing binary at 76.1005 d?) |
| 26.35118 d | 652.4 | 5.98 | 6.304 | 5 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 11.2) |

![Periodogram, TESS](figures/residual_tess.svg)

