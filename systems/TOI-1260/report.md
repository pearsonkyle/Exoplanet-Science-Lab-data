# TOI-1260

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 355867695 | 7 | 2 min | 108,057 | 2458683 to 2460367 |

## TOI-1260 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | folded (SNR 23.9) | — | 0.03274 +0.00087 −0.00082 | 88.53 +0.86 −0.81 | 0.305 +0.145 −0.173 | 11.90 +0.46 −0.65 | 1.982 +0.034 −0.038 | 1072 +57 −53 | ok, 47 windows |

TESS: too shallow to time transit by transit; all 64 transits folded at one period: T0 2459525.29999 ± 0.0017, P 3.1274655 ± 0.0000109 d, 1070 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 3.269 +0.389 −0.402 g/cm³, every a/R★ from it): Rp/R★ 0.03137 +0.00133 −0.00132, i 88.68 +0.81 −0.78°, b 0.275 +0.147 −0.168, a/R★ 11.91 +0.46 −0.51.

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 369.5 m/s, mass < 2.071 M Jup (95%), e held. The catalogue: K 4.93 m/s, 0.02693277 M Jup, e 0.

![TOI-1260 b folded, TESS](figures/TOI-1260_b_tess_fold.svg)

## TOI-1260 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 19.8) | — | 0.03869 +0.00112 −0.00107 | 87.93 +0.19 −0.20 | 0.759 +0.032 −0.036 | 21.01 +1.06 −1.05 | 1.934 +0.049 −0.049 | 1497 +88 −81 | ok, 22 windows |

TESS: too shallow to time transit by transit; all 29 transits folded at one period: T0 2459525.35379 ± 0.00154, P 7.4931385 ± 0.0000238 d, 1320 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 3.269 +0.389 −0.402 g/cm³, every a/R★ from it): Rp/R★ 0.03861 +0.00121 −0.00117, i 88.00 +0.14 −0.18°, b 0.745 +0.032 −0.031, a/R★ 21.33 +0.81 −0.91.

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 544.4 m/s, mass < 4.107 M Jup (95%), e held. The catalogue: K 5.67 m/s, 0.04153184 M Jup, e 0.

![TOI-1260 c folded, TESS](figures/TOI-1260_c_tess_fold.svg)

## TOI-1260 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 6.11 | 0.04350 +0.00129 −0.00129 | 89.24 +0.22 −0.18 | 0.478 +0.086 −0.121 | 36.17 +1.84 −1.90 | 3.255 +0.092 −0.082 | 1892 +114 −111 | ok, 7 windows |

**All missions on one line:** 7 times over 4.0 yr; T0 2459726.343191 ± 0.001360, P 16.60813909 ± 3.9e-5 d; χ²ᵣ 0.2421, scatter 3.047 min (median error 6.11 min). No flag.

![O − C of TOI-1260 d](figures/TOI-1260_d_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 3.269 +0.389 −0.402 g/cm³, every a/R★ from it): Rp/R★ 0.04355 +0.00121 −0.00118, i 89.25 +0.16 −0.17°, b 0.477 +0.079 −0.092, a/R★ 36.26 +1.39 −1.55.

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 703.5 m/s, mass < 6.94 M Jup (95%), e held. The catalogue: K 3.9 m/s, 0.03725281 M Jup, e 0.

![TOI-1260 d folded, TESS](figures/TOI-1260_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1260 b, TOI-1260 c, TOI-1260 d, TOI-1260.03 subtracted; 107,658 points over 1684.1 d, white noise 1789 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.05622 d | 1239 | 0.893 | 6.653 | 5 | candidate |
| 77.98043 d | 1649 | 0.969 | 6.634 | 3 | alias |
| 41.43548 d | 697 | 4.73 | 6.587 | 3 | candidate |
| 72.87186 d | 1265 | 1.36 | 6.44 | 3 | candidate |
| 38.35373 d | 1096 | 1.34 | 6.381 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

