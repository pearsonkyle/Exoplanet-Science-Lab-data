# TIC 434398831

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 434398831 | 7 | 30 min, 10 min, 3 min | 34,655 | 2458468 to 2460286 |

## TIC 434398831 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | folded (SNR 7.97) | — | 0.03671 +0.00207 −0.00203 | 89.30 +0.48 −0.72 | 0.128 +0.128 −0.087 | 10.36 +0.39 −0.37 | 2.782 +0.107 −0.105 | 1348 +156 −145 | ok, 47 windows |

TESS: too shallow to time transit by transit; all 51 transits folded at one period: T0 2459375.26898 ± 0.00361, P 3.6855076 ± 0.0000253 d, 1190 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.545 +0.110 −0.147 g/cm³, every a/R★ from it): Rp/R★ 0.03680 +0.00200 −0.00206, i 89.28 +0.47 −0.75°, b 0.130 +0.135 −0.086, a/R★ 10.35 +0.24 −0.34.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 3993 m/s, mass < 30.78 M Jup (95%), e held.

![TIC 434398831 b folded, TESS](figures/TIC_434398831_b_tess_fold.svg)

## TIC 434398831 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | 13 | 7.28 | 0.05808 +0.00148 −0.00135 | 89.42 +0.40 −0.53 | 0.153 +0.133 −0.107 | 14.99 +0.38 −0.45 | 3.334 +0.068 −0.068 | 3373 +174 −155 | ok, 13 windows |

**All missions on one line:** 13 times over 4.9 yr; T0 2459867.941743 ± 0.001840, P 6.21028626 ± 2.2e-5 d; χ²ᵣ 1.885, scatter 29.71 min (median error 7.28 min). No flag.

No period stands out in the O − C.

Period change (not significant): 7171 ± 5530 ms/yr (ΔBIC -0.6041).

![O − C of TIC 434398831 c](figures/TIC_434398831_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.545 +0.110 −0.147 g/cm³, every a/R★ from it): Rp/R★ 0.05812 +0.00138 −0.00139, i 89.19 +0.52 −0.55°, b 0.208 +0.131 −0.133, a/R★ 14.66 +0.34 −0.48.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 3468 m/s, mass < 31.87 M Jup (95%), e held.

![TIC 434398831 c folded, TESS](figures/TIC_434398831_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 434398831 b, TIC 434398831 c subtracted; 34,434 points over 1817.26 d, white noise 1483 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 26.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.58827 d | 661300 | 0.28 | 326.1 | 0 | threshold (0 transits with data) |
| 88.02128 d | 706100 | 0.309 | 253.5 | 0 | residue (0 transits with data) |
| 98.47543 d | 696800 | 0.28 | 250.4 | 1 | residue (1 transit with data) |
| 86.1658 d | 695700 | 0.28 | 250.2 | 1 | residue (1 transit with data) |
| 78.24133 d | 625600 | 0.28 | 244.6 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

