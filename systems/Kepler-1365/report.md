# Kepler-1365

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63122176 | 8 | 10 min, 2 min | 88,089 | 2459391 to 2460559 |
| Kepler | kplr006607357 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1365 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 13.5) | — | 0.00803 +0.00029 −0.00030 | 86.10 +0.38 −0.38 | 0.680 +0.041 −0.049 | 9.96 +0.43 −0.38 | 4.404 +0.167 −0.154 | 64 +5 −5 | ok, 176 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455691.18716 ± 0.00381, P 7.6999199 ± 0.0000691 d, 52.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.315 +0.042 −0.036 g/cm³, every a/R★ from it): Rp/R★ 0.00802 +0.00031 −0.00031, i 86.10 +0.41 −0.40°, b 0.679 +0.042 −0.053, a/R★ 9.95 +0.42 −0.40.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 10290 m/s, mass < 106.8 M Jup (95%), e held.

![Kepler-1365 b folded, Kepler](figures/Kepler-1365_b_kepler_fold.svg)

## Kepler-1365 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 280 | folded (SNR 12.2) | — | 0.00695 +0.00028 −0.00031 | 84.77 +0.67 −0.57 | 0.658 +0.049 −0.063 | 7.23 +0.33 −0.29 | 3.855 +0.182 −0.153 | 48 +4 −4 | ok, 277 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 305 transits folded at one period: T0 2455689.13448 ± 0.00331, P 4.7746602 ± 0.0000372 d, 40.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.315 +0.042 −0.036 g/cm³, every a/R★ from it): Rp/R★ 0.00703 +0.00049 −0.00051, i 84.67 +1.08 −0.79°, b 0.672 +0.084 −0.124, a/R★ 7.24 +0.30 −0.29.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 11460 m/s, mass < 100 M Jup (95%), e held.

![Kepler-1365 c folded, Kepler](figures/Kepler-1365_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1365 b, Kepler-1365 c subtracted; 87,655 points over 1168.56 d, white noise 4777 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5850024 d | 335.1 | 4.68 | 7.269 | 361 | threshold |
| 0.5006925 d | 321.1 | 3.93 | 6.822 | 416 | alias (inconsistent depths: χ²/dof 1.3) |
| 95.20812 d | 9319 | 1.23 | 6.646 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.001398 d | 520.4 | 2.37 | 6.251 | 208 | candidate |
| 1.17001 d | 370.6 | 5.57 | 6.222 | 180 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1365 b, Kepler-1365 c subtracted; 65,040 points over 1470.42 d, white noise 136.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.873156 d | 37.79 | 0.419 | 6.031 | 0 |  (0 transits with data) |
| 1.331941 d | 32.65 | 0.385 | 5.859 | 0 |  (0 transits with data) |
| 31.25206 d | 59.12 | 2.57 | 5.664 | 44 | candidate |
| 2.148412 d | 31.4 | 0.616 | 5.603 | 0 |  (0 transits with data) |
| 2.946493 d | 29.76 | 0.912 | 5.491 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

