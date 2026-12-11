# HIP 113103

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121490076 | 6 | 30 min, 2 min, 3 min | 68,359 | 2458325 to 2461260 |

## HIP 113103 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 13.3) | — | 0.02464 +0.00123 −0.00134 | 88.01 +0.17 −0.15 | 0.699 +0.042 −0.051 | 20.05 +0.50 −0.51 | 2.174 +0.121 −0.114 | 607 +62 −64 | ok, 13 windows |

TESS: too shallow to time transit by transit; all 26 transits folded at one period: T0 2459794.37673 ± 0.00134, P 7.6102597 ± 0.000012 d, 644 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HIP 113103 b folded, TESS](figures/HIP_113103_b_tess_fold.svg)

## HIP 113103 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 9 | 7.25 | 0.03422 +0.00073 −0.00069 | 88.76 +0.07 −0.06 | 0.757 +0.019 −0.026 | 30.35 +0.73 −0.73 | 2.966 +0.084 −0.072 | 1171 +50 −47 | ok, 9 windows |

**All missions on one line:** 9 times over 8.0 yr; T0 2460644.848059 ± 0.002400, P 14.24561600 ± 4.0e-5 d; χ²ᵣ 3.803, scatter 40.92 min (median error 7.25 min). Flags: excess scatter.

Period change (not significant): -1432 ± 3080 ms/yr (ΔBIC 1.377).

![O − C of HIP 113103 c](figures/HIP_113103_c_oc.svg)

![HIP 113103 c folded, TESS](figures/HIP_113103_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 113103 b, HIP 113103 c subtracted; 67,843 points over 2934.96 d, white noise 586 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 10.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.86226 d | 2308 | 2.09 | 14.69 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 71.23098 d | 2307 | 2.09 | 14.68 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 66.14305 d | 2207 | 2.27 | 14.29 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 61.88097 d | 2242 | 2.3 | 13.8 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 58.53625 d | 2207 | 2.51 | 13.44 | 2 | alias (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

