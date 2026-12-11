# HAT-P-8

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188876052 | 2 | 2 min | 36,939 | 2459825 to 2460584 |

## HAT-P-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | 17 | 0.574 | 0.09233 +0.00047 −0.00049 | 87.90 +0.96 −0.70 | 0.235 +0.073 −0.105 | 6.41 +0.11 −0.12 | 3.937 +0.013 −0.013 | 8525 +87 −90 | ok, 17 windows |

**All missions on one line:** 17 times over 2.1 yr; T0 2460193.514802 ± 0.000123, P 3.07634423 ± 1.0e-6 d; χ²ᵣ 1.574, scatter 0.6675 min (median error 0.574 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4569 ± 4200 ms/yr (ΔBIC 0.9703).

![O − C of HAT-P-8 b](figures/HAT-P-8_b_oc.svg)

![HAT-P-8 b folded, TESS](figures/HAT-P-8_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-8 b subtracted; 36,624 points over 759.079 d, white noise 879.5 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 3.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.93546 d | 679.8 | 0.662 | 5.186 | 6 | candidate |
| 1.908371 d | 182.7 | 2.38 | 4.976 | 28 | candidate |
| 9.535701 d | 396.5 | 2.2 | 4.835 | 6 | candidate |
| 5.710114 d | 253.6 | 3.89 | 4.805 | 9 | candidate |
| 2.057795 d | 175.8 | 2.56 | 4.67 | 26 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

