# HATS-51

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 53458803 | 8 | 30 min, 2 min | 92,058 | 2458468 to 2461345 |

## HATS-51 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | 55 | 1.71 | 0.10062 +0.00078 −0.00066 | 88.66 +0.86 −0.90 | 0.194 +0.120 −0.123 | 8.26 +0.13 −0.26 | 3.367 +0.019 −0.018 | 10125 +158 −133 | ok, 55 windows |

**All missions on one line:** 55 times over 7.9 yr; T0 2460112.917529 ± 0.000162, P 3.34886930 ± 4.8e-7 d; χ²ᵣ 0.9474, scatter 1.677 min (median error 1.71 min). No flag.

No period stands out in the O − C.

Period change (not significant): -34.21 ± 49.9 ms/yr (ΔBIC 3.538).

![O − C of HATS-51 b](figures/HATS-51_b_oc.svg)

![HATS-51 b folded, TESS](figures/HATS-51_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-51 b subtracted; 91,204 points over 2876.93 d, white noise 2992 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.95919 d | 1728 | 4.14 | 7.637 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 84.00236 d | 1728 | 4.14 | 7.637 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 75.31246 d | 1728 | 4.14 | 7.636 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 40.7901 d | 985.3 | 6.29 | 7.56 | 4 | alias |
| 97.05051 d | 1346 | 6.83 | 7.557 | 2 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

