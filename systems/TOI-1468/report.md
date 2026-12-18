# TOI-1468

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243185500 | 5 | 2 min | 72,274 | 2458765 to 2460610 |

## TOI-1468 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | folded (SNR 23.7) | — | 0.03532 +0.00086 −0.00081 | 87.82 +0.37 −0.32 | 0.466 +0.054 −0.070 | 12.26 +0.35 −0.37 | 1.086 +0.017 −0.018 | 1248 +62 −56 | ok, 53 windows |

TESS: too shallow to time transit by transit; all 71 transits folded at one period: T0 2459687.13316 ± 0.000946, P 1.8805216 ± 0.00000334 d, 1250 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 9.933 +0.807 −0.736 g/cm³, every a/R★ from it): Rp/R★ 0.03532 +0.00083 −0.00080, i 87.85 +0.33 −0.28°, b 0.461 +0.049 −0.061, a/R★ 12.29 +0.32 −0.31.

**Transits and velocities in one fit** (60 velocities: CARMENES VIS, 60; left out as too coarse for this planet: Gaia RVS): K 3.52 +0.63 −0.59 m/s, mass 0.0106 +0.0019 −0.0018 M Jup (3.4 M⊕), e 0.071 +0.079 −0.048 (consistent with zero: under 0.214 at 95%). The catalogue: K 3.16 m/s, 0.00956491 M Jup, e 0.0099. Also fitted as velocity signals: TOI-1468 c (K 3.4 m/s).

![TOI-1468 b folded, TESS](figures/TOI-1468_b_tess_fold.svg)

## TOI-1468 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 3.03 | 0.05279 +0.00104 −0.00114 | 89.22 +0.06 −0.06 | 0.621 +0.033 −0.036 | 49.97 +1.35 −1.34 | 1.849 +0.035 −0.031 | 2787 +111 −119 | ok, 8 windows |

**All missions on one line:** 8 times over 3.0 yr; T0 2459434.823082 ± 0.000640, P 15.53247400 ± 2.7e-5 d; χ²ᵣ 0.4552, scatter 2.109 min (median error 3.03 min). No flag.

Period change (not significant): -2256 ± 4780 ms/yr (ΔBIC 1.857).

![O − C of TOI-1468 c](figures/TOI-1468_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 9.933 +0.807 −0.736 g/cm³, every a/R★ from it): Rp/R★ 0.05352 +0.00113 −0.00099, i 89.21 +0.05 −0.04°, b 0.695 +0.023 −0.025, a/R★ 50.22 +1.33 −1.27.

**Transits and velocities in one fit** (65 velocities: CARMENES VIS, 65; left out as too coarse for this planet: Gaia RVS): K 3.13 +0.58 −0.60 m/s, mass 0.0188 +0.0037 −0.0035 M Jup (6.0 M⊕), e 0.134 +0.144 −0.097 (consistent with zero: under 0.342 at 95%). The catalogue: K 2.12 m/s, 0.01290004 M Jup, e 0.111. Also fitted as velocity signals: TOI-1468 b (K 3.6 m/s).

![TOI-1468 c folded, TESS](figures/TOI-1468_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1468 b, TOI-1468 c subtracted; 71,975 points over 1845.61 d, white noise 1816 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 6.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.63976 d | 587 | 1.98 | 5.571 | 7 | candidate |
| 9.067691 d | 622.2 | 0.932 | 5.48 | 13 | candidate |
| 4.532679 d | 455.4 | 0.934 | 5.442 | 24 | alias |
| 4.120273 d | 586 | 0.51 | 5.182 | 24 | candidate |
| 0.5068581 d | 398.8 | 0.134 | 5.152 | 197 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

