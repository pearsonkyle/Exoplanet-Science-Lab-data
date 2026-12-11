# HAT-P-9

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 371234684 | 3 | 2 min | 45,223 | 2458843 to 2459963 |

## HAT-P-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | 17 | 1.37 | 0.10779 +0.00080 −0.00099 | 86.66 +0.49 −0.41 | 0.478 +0.044 −0.058 | 8.60 +0.24 −0.24 | 3.353 +0.025 −0.025 | 11620 +174 −213 | ok, 17 windows |

**All missions on one line:** 17 times over 3.1 yr; T0 2459403.802126 ± 0.000229, P 3.92281245 ± 1.9e-6 d; χ²ᵣ 0.7748, scatter 1.219 min (median error 1.37 min). No flag.

No period stands out in the O − C.

Period change (not significant): 276.1 ± 476 ms/yr (ΔBIC 2.497).

![O − C of HAT-P-9 b](figures/HAT-P-9_b_oc.svg)

![HAT-P-9 b folded, TESS](figures/HAT-P-9_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-9 b subtracted; 45,060 points over 1120.03 d, white noise 2835 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.3519 d | 2430 | 1.56 | 6.58 | 2 | untested (single event: one transit carries 57% of the SNR²) |
| 40.31331 d | 2425 | 1.56 | 6.563 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 3.18933 d | 526.4 | 2.39 | 5.512 | 19 | unstable |
| 7.146861 d | 675.5 | 2.78 | 4.99 | 8 | candidate (single event: one transit carries 54% of the SNR²) |
| 4.932907 d | 360.2 | 5.52 | 4.977 | 14 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

