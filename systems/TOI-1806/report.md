# TOI-1806

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 166648874 | 2 | 2 min | 30,813 | 2458901 to 2459636 |

## TOI-1806 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | folded (SNR 9.35) | — | 0.03346 +0.00226 −0.00249 | 83.11 +2.26 −1.81 | 0.532 +0.116 −0.159 | 4.46 +0.25 −0.22 | 0.773 +0.042 −0.054 | 1120 +156 −160 | ok, 86 windows |

TESS: too shallow to time transit by transit; all 104 transits folded at one period: T0 2459268.59137 ± 0.000886, P 0.5018942 ± 0.0000021 d, 1290 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 6.840 +1.139 −0.990 g/cm³, every a/R★ from it): Rp/R★ 0.03159 +0.00405 −0.00422, i 82.49 +3.33 −2.37°, b 0.583 +0.168 −0.244, a/R★ 4.50 +0.24 −0.23.

**Transits and velocities in one fit** (9 velocities: CARMENES VIS, 9; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 45.34 m/s, mass < 0.09736 M Jup (95%), e held.

![TOI-1806 c folded, TESS](figures/TOI-1806_c_tess_fold.svg)

## TOI-1806 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | folded (SNR 11.5) | — | 0.06831 +0.00376 −0.00401 | 88.44 +0.16 −0.15 | 0.780 +0.040 −0.050 | 28.65 +1.63 −1.50 | 1.601 +0.073 −0.078 | 4666 +528 −532 | ok, 6 windows |

TESS: too shallow to time transit by transit; all 8 transits folded at one period: T0 2459265.85655 ± 0.00135, P 8.1960650 ± 0.0000521 d, 4260 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 6.840 +1.139 −0.990 g/cm³, every a/R★ from it): Rp/R★ 0.06809 +0.00399 −0.00389, i 88.47 +0.16 −0.16°, b 0.771 +0.047 −0.048, a/R★ 28.96 +1.53 −1.47.

**Transits and velocities in one fit** (11 velocities: CARMENES VIS, 11; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 69.25 m/s, mass < 0.2528 M Jup (95%), e 0.608 +0.199 −0.234, ω 17.1 +130.5 −174.7°.

![TOI-1806 d folded, TESS](figures/TOI-1806_d_tess_fold.svg)

## TOI-1806.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 2 | 6.33 | 0.07056 +0.00458 −0.00432 | 89.22 +0.19 −0.15 | 0.584 +0.095 −0.124 | 43.14 +2.34 −2.09 | 2.411 +0.135 −0.156 | 4979 +667 −591 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**All 3 planets of the star in one fit** (TESS; one stellar density, 6.840 +1.139 −0.990 g/cm³, every a/R★ from it): Rp/R★ 0.07051 +0.00420 −0.00423, i 89.24 +0.19 −0.15°, b 0.578 +0.091 −0.130, a/R★ 43.61 +2.30 −2.21.

**Transits and velocities in one fit** (12 velocities: CARMENES VIS, 12; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 33.7 m/s, mass < 0.1912 M Jup (95%), e 0.277 +0.213 −0.170 (consistent with zero: under 0.674 at 95%).

![TOI-1806.01 folded, TESS](figures/TOI-1806.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1806 c, TOI-1806 d, TOI-1806.01 subtracted; 30,726 points over 735.093 d, white noise 5116 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.242729 d | 1674 | 0.388 | 5.576 | 35 | candidate |
| 1.451493 d | 2163 | 0.267 | 5.524 | 30 | candidate |
| 21.01143 d | 3548 | 0.968 | 5.476 | 3 | candidate |
| 0.5986956 d | 1731 | 0.162 | 5.383 | 73 | candidate |
| 1.362681 d | 1733 | 0.369 | 5.281 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

