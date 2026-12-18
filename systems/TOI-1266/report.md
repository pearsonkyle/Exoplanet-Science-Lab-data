# TOI-1266

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 467179528 | 9 | 2 min | 138,673 | 2458683 to 2460395 |

## TOI-1266 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | 19 | 2.41 | 0.05420 +0.00074 −0.00082 | 89.22 +0.14 −0.13 | 0.505 +0.060 −0.074 | 36.98 +1.49 −1.48 | 2.080 +0.024 −0.021 | 2937 +81 −88 | ok, 19 windows |

**All missions on one line:** 19 times over 4.7 yr; T0 2459377.379335 ± 0.000874, P 10.89475542 ± 1.8e-5 d; χ²ᵣ 5.123, scatter 5.4 min (median error 2.41 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 2054.5 d, half-amplitude 7.157 ± 2.38 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 5.51e-7 (near the sampling: an alias is possible).

![O − C of TOI-1266 b](figures/TOI-1266_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 8.050 +1.085 −0.943 g/cm³, every a/R★ from it): Rp/R★ 0.05415 +0.00077 −0.00081, i 89.21 +0.15 −0.13°, b 0.508 +0.060 −0.076, a/R★ 36.97 +1.59 −1.50.

**Transits and velocities in one fit** (12 velocities: CARMENES VIS, 12; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 18.01 m/s, mass < 0.06749 M Jup (95%), e 0.647 +0.203 −0.401 (consistent with zero: under 0.898 at 95%). The catalogue: K 2.17 m/s, 0.01403273 M Jup, e 0.039.

![TOI-1266 b folded, TESS](figures/TOI-1266_b_tess_fold.svg)

## TOI-1266 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | folded (SNR 17.3) | — | 0.04110 +0.00126 −0.00122 | 89.19 +0.07 −0.06 | 0.741 +0.031 −0.035 | 52.66 +2.43 −2.17 | 1.991 +0.064 −0.049 | 1689 +105 −99 | ok, 11 windows |

TESS: too shallow to time transit by transit; all 16 transits folded at one period: T0 2459536.03489 ± 0.00161, P 18.8016250 ± 0.0000612 d, 1500 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 8.050 +1.085 −0.943 g/cm³, every a/R★ from it): Rp/R★ 0.04114 +0.00119 −0.00139, i 89.20 +0.07 −0.06°, b 0.740 +0.030 −0.041, a/R★ 53.18 +2.29 −2.16.

**Transits and velocities in one fit** (12 velocities: CARMENES VIS, 12; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 6.362 m/s, mass < 0.03824 M Jup (95%), e 0.429 +0.231 −0.257 (consistent with zero: under 0.786 at 95%). The catalogue: K 1.23 m/s, 0.00997394 M Jup, e 0.071.

![TOI-1266 c folded, TESS](figures/TOI-1266_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1266 b, TOI-1266 c subtracted; 138,100 points over 1711.39 d, white noise 1836 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.43936 d | 1312 | 0.759 | 5.947 | 4 | candidate |
| 58.23466 d | 1180 | 1.17 | 5.806 | 3 | candidate |
| 81.39064 d | 1188 | 0.819 | 5.749 | 4 | candidate |
| 70.38751 d | 1074 | 0.91 | 5.236 | 4 | candidate |
| 4.718776 d | 354.2 | 0.668 | 4.888 | 41 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

