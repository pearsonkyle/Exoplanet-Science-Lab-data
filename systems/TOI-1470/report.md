# TOI-1470

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 284441182 | 6 | 2 min | 86,065 | 2458765 to 2460636 |

## TOI-1470 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | folded (SNR 21.7) | — | 0.04148 +0.00113 −0.00117 | 87.33 +0.34 −0.33 | 0.583 +0.050 −0.056 | 12.50 +0.52 −0.46 | 1.332 +0.026 −0.024 | 1721 +95 −96 | ok, 50 windows |

TESS: too shallow to time transit by transit; all 60 transits folded at one period: T0 2459701.49294 ± 0.00114, P 2.5270941 ± 0.00000532 d, 1680 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 5.918 +0.682 −0.618 g/cm³, every a/R★ from it): Rp/R★ 0.04141 +0.00103 −0.00092, i 87.37 +0.32 −0.31°, b 0.576 +0.045 −0.053, a/R★ 12.60 +0.47 −0.45.

**Transits and velocities in one fit** (38 velocities: CARMENES VIS, 38; left out as too coarse for this planet: Gaia RVS): K 4.93 +1.48 −1.36 m/s, mass 0.0198 +0.0059 −0.0055 M Jup (6.3 M⊕), e 0.122 +0.087 −0.073 (consistent with zero: under 0.28 at 95%). The catalogue: K 5.67 m/s, 0.0230313 M Jup, e 0.3. Also fitted as velocity signals: TOI-1470 c (K 5.7 m/s).

![TOI-1470 b folded, TESS](figures/TOI-1470_b_tess_fold.svg)

## TOI-1470 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 4 | 7.24 | 0.04809 +0.00217 −0.00197 | 89.58 +0.25 −0.18 | 0.341 +0.130 −0.198 | 46.29 +1.80 −1.50 | 2.931 +0.137 −0.116 | 2313 +213 −185 | ok, 4 windows |

**All missions on one line:** 4 times over 5.0 yr; T0 2459821.289790 ± 0.002280, P 18.08819466 ± 5.8e-5 d; χ²ᵣ 0.7595, scatter 4.61 min (median error 7.24 min). No flag.

![O − C of TOI-1470 c](figures/TOI-1470_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 5.918 +0.682 −0.618 g/cm³, every a/R★ from it): Rp/R★ 0.04842 +0.00186 −0.00217, i 89.59 +0.22 −0.17°, b 0.340 +0.118 −0.182, a/R★ 46.78 +1.73 −1.69.

**Transits and velocities in one fit** (39 velocities: CARMENES VIS, 39; left out as too coarse for this planet: Gaia RVS): K 5.11 +1.23 −1.35 m/s, mass 0.0394 +0.0095 −0.0106 M Jup (12.5 M⊕), e 0.099 +0.085 −0.067 (consistent with zero: under 0.26 at 95%). The catalogue: K 2.91 m/s, 0.02277959 M Jup, e 0.5. Also fitted as velocity signals: TOI-1470 b (K 4.8 m/s).

![TOI-1470 c folded, TESS](figures/TOI-1470_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1470 b, TOI-1470 c subtracted; 85,646 points over 1871.32 d, white noise 2782 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.89219 d | 2242 | 0.942 | 6.187 | 3 | candidate |
| 2.314923 d | 865.5 | 0.308 | 5.645 | 51 | unstable |
| 2.417243 d | 858.2 | 0.257 | 5.111 | 51 | unstable |
| 10.39773 d | 1276 | 0.597 | 5.067 | 10 | candidate |
| 4.835612 d | 894.6 | 0.463 | 5.034 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

