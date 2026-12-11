# HIP 9618

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 306263608 | 6 | 2 min | 84,468 | 2458765 to 2460636 |

## HIP 9618 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 1.6 | 0.03682 +0.00040 −0.00037 | 89.70 +0.20 −0.18 | 0.175 +0.094 −0.113 | 32.71 +0.40 −0.66 | 4.960 +0.028 −0.029 | 1356 +30 −27 | ok, 5 windows |

**All missions on one line:** 5 times over 5.1 yr; T0 2459743.748531 ± 0.000505, P 20.77291277 ± 1.9e-5 d; χ²ᵣ 0.6503, scatter 1.118 min (median error 1.6 min). No flag.

![O − C of HIP 9618 b](figures/HIP_9618_b_oc.svg)

![HIP 9618 b folded, TESS](figures/HIP_9618_b_tess_fold.svg)

## HIP 9618 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 1.76 | 0.03262 +0.00038 −0.00043 | 89.74 +0.10 −0.07 | 0.272 +0.067 −0.100 | 60.94 +1.39 −1.33 | 6.558 +0.038 −0.030 | 1064 +25 −28 | ok, 4 windows |

**All missions on one line:** 4 times over 5.0 yr; T0 2459883.024453 ± 0.000605, P 52.56352227 ± 4.4e-5 d; χ²ᵣ 0.6363, scatter 0.9814 min (median error 1.76 min). No flag.

![O − C of HIP 9618 c](figures/HIP_9618_c_oc.svg)

![HIP 9618 c folded, TESS](figures/HIP_9618_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 9618 b, HIP 9618 c, TOI-1471.03, TOI-1471.04 subtracted; 84,055 points over 1871.32 d, white noise 495 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.90882 d | 232.5 | 1.1 | 6.505 | 10 | candidate (one transit deviates (epoch 125, 4.2σ; another planet's transit or a gap's edge?)) |
| 23.82773 d | 171 | 2.9 | 6.304 | 7 | candidate (single event: one transit carries 60% of the SNR²) |
| 5.956838 d | 146.2 | 1.37 | 6.206 | 19 | candidate (one transit deviates (epoch 250, 4.8σ; another planet's transit or a gap's edge?)) |
| 20.38029 d | 331.1 | 0.722 | 5.636 | 5 | residue (single event: one transit carries 76% of the SNR²) |
| 18.84045 d | 156.4 | 3.04 | 5.457 | 7 | unstable (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

