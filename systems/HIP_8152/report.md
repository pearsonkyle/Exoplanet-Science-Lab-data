# HIP 8152

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164767175 | 5 | 2 min | 83,547 | 2458386 to 2461318 |

## HIP 8152 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 9 | 6.73 | 0.02569 +0.00072 −0.00071 | 88.12 +0.20 −0.19 | 0.667 +0.037 −0.045 | 20.25 +0.90 −0.83 | 3.161 +0.072 −0.060 | 660 +38 −36 | ok, 9 windows |

**All missions on one line:** 9 times over 8.0 yr; T0 2460661.570486 ± 0.001660, P 10.75112292 ± 1.8e-5 d; χ²ᵣ 1.151, scatter 9.11 min (median error 6.73 min). No flag.

Period change (not significant): 2003 ± 2160 ms/yr (ΔBIC 1.205).

![O − C of HIP 8152 b](figures/HIP_8152_b_oc.svg)

![HIP 8152 b folded, TESS](figures/HIP_8152_b_tess_fold.svg)

## HIP 8152 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 5 | 8.19 | 0.02388 +0.00082 −0.00073 | 89.23 +0.30 −0.24 | 0.408 +0.103 −0.149 | 30.53 +1.33 −1.55 | 4.603 +0.139 −0.099 | 570 +40 −34 | ok, 5 windows |

**All missions on one line:** 5 times over 7.9 yr; T0 2460613.684146 ± 0.002090, P 19.60513470 ± 4.0e-5 d; χ²ᵣ 0.03529, scatter 1.169 min (median error 8.19 min). No flag.

![O − C of HIP 8152 c](figures/HIP_8152_c_oc.svg)

![HIP 8152 c folded, TESS](figures/HIP_8152_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 8152 b, HIP 8152 c subtracted; 82,755 points over 2932.3 d, white noise 758.1 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 5.84. Listed: 5.839271 d (169.2 ppm, SNR 8.501, 23 transits); 40.75341 d (354.2 ppm, SNR 8.477, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.839271 d | 169.2 | 3.07 | 8.501 | 23 | candidate |
| 40.75341 d | 354.2 | 6.24 | 8.477 | 3 | candidate |
| 74.48037 d | 387.4 | 5.22 | 7.114 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 1.946492 d | 69.57 | 3.93 | 6.597 | 63 | alias |
| 7.785994 d | 107.8 | 4.69 | 5.962 | 17 | alias |

![Periodogram, TESS](figures/residual_tess.svg)
