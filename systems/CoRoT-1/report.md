# CoRoT-1

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 36352297 | 3 | 2 min | 45,417 | 2458468 to 2460689 |

## CoRoT-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | 41 | 2.12 | 0.14032 +0.00142 −0.00151 | 84.55 +1.00 −1.00 | 0.462 +0.066 −0.072 | 4.86 +0.16 −0.17 | 2.502 +0.025 −0.028 | 19688 +400 −420 | ok, 41 windows |

**All missions on one line:** 41 times over 6.1 yr; T0 2459378.975782 ± 0.000229, P 1.50896825 ± 4.0e-7 d; χ²ᵣ 0.7773, scatter 1.865 min (median error 2.12 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6.196 ± 41.7 ms/yr (ΔBIC 3.692).

![O − C of CoRoT-1 b](figures/CoRoT-1_b_oc.svg)

![CoRoT-1 b folded, TESS](figures/CoRoT-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-1 b subtracted; 45,260 points over 2220.61 d, white noise 7794 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.86368 d | 11730 | 1.11 | 9.632 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 35.94266 d | 11730 | 1.11 | 9.632 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 32.72391 d | 11730 | 1.11 | 9.632 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 42.1635 d | 11740 | 1.11 | 9.631 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 37.80176 d | 11740 | 1.11 | 9.631 | 2 | alias (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

