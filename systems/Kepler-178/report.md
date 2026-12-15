# Kepler-178

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158394235 | 4 | 2 min | 64,134 | 2460313 to 2460559 |
| Kepler | kplr009941859 | 21 | 29 min, 59 s | 461,150 | 2454965 to 2456424 |

## Kepler-178 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 66) | — | 0.02430 +0.00043 −0.00053 | 88.95 +0.32 −0.30 | 0.380 +0.086 −0.108 | 20.67 +0.71 −0.89 | 3.370 +0.051 −0.040 | 590 +21 −26 | ok, 117 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455689.62688 ± 0.00286, P 9.5766704 ± 0.000065 d, 635 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-178 b folded, Kepler](figures/Kepler-178_b_kepler_fold.svg)

## Kepler-178 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 36.3) | — | 0.02848 +0.00081 −0.00080 | 88.50 +0.07 −0.07 | 0.888 +0.010 −0.011 | 33.99 +1.24 −1.12 | 2.393 +0.052 −0.053 | 811 +47 −45 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455697.37597 ± 0.00191, P 20.5527414 ± 0.0000934 d, 637 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-178 c folded, Kepler](figures/Kepler-178_c_kepler_fold.svg)

## Kepler-178 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.65) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 8.87 | 0.02966 +0.00059 −0.00062 | 89.59 +0.04 −0.03 | 0.684 +0.032 −0.037 | 96.56 +3.95 −3.68 | 5.884 +0.095 −0.089 | 880 +36 −36 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.65; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 4.0 yr; T0 2455746.609925 ± 0.004010, P 96.67812526 ± 7.7e-4 d; χ²ᵣ 6.003, scatter 19.99 min (median error 8.87 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -170200 ± 135000 ms/yr (ΔBIC -6.969).

![O − C of Kepler-178 d](figures/Kepler-178_d_oc.svg)

**Velocities:** no velocities.

![Kepler-178 d folded, Kepler](figures/Kepler-178_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-178 b, Kepler-178 c, Kepler-178 d subtracted; 63,762 points over 246.343 d, white noise 15380 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.27493 d | 7672 | 5.19 | 7.06 | 2 | untested (single event: one transit carries 56% of the SNR²) |
| 13.56609 d | 4716 | 3.83 | 6.553 | 6 | alias |
| 53.26627 d | 6331 | 2.65 | 5.824 | 3 | alias |
| 1.498713 d | 3028 | 0.548 | 5.564 | 59 | candidate |
| 1.851714 d | 3737 | 0.44 | 5.529 | 48 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-178 b, Kepler-178 c, Kepler-178 d subtracted; 459,837 points over 1459.46 d, white noise 251 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.854301 d | 80.56 | 0.72 | 6.158 | 77 | alias |
| 6.655996 d | 78.52 | 1.28 | 6.086 | 123 | alias |
| 1.656964 d | 80.35 | 0.282 | 5.795 | 178 | alias |
| 11.56288 d | 104.4 | 1.15 | 5.785 | 49 | alias |
| 1.86498 d | 54.46 | 0.63 | 5.588 | 155 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

