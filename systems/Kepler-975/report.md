# Kepler-975

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122450762 | 2 | 2 min | 33,908 | 2460313 to 2460533 |
| Kepler | kplr003338885 | 19 | 29 min, 59 s | 201,197 | 2454965 to 2456424 |

## Kepler-975 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 631 | folded (SNR 50.6) | — | 0.01858 +0.00048 −0.00048 | 86.01 +0.67 −0.61 | 0.533 +0.063 −0.073 | 7.67 +0.29 −0.29 | 1.712 +0.046 −0.055 | 345 +18 −18 | ok, not converged, 625 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 674 transits folded at one period: T0 2455693.97365 ± 0.00139, P 1.9703375 ± 0.0000065 d, 345 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.289 +0.272 −0.370 g/cm³, every a/R★ from it): Rp/R★ 0.01883 +0.00092 −0.00035, i 86.00 +0.65 −0.64°, b 0.531 +0.063 −0.060, a/R★ 7.77 +0.30 −0.44 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the amplitude is not measured: K < 25710 m/s, mass < 158.7 M Jup (95%), e held.

![Kepler-975 b folded, Kepler](figures/Kepler-975_b_kepler_fold.svg)

## Kepler-975 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 244 | folded (SNR 42.7) | — | 0.03341 +0.00204 −0.00199 | 86.19 +0.13 −0.13 | 0.954 +0.005 −0.005 | 14.34 +0.45 −0.43 | 1.071 +0.038 −0.031 | 1117 +141 −129 | ok, not converged, 239 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 265 transits folded at one period: T0 2455692.02711 ± 0.000766, P 5.0582227 ± 0.0000092 d, 627 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.289 +0.272 −0.370 g/cm³, every a/R★ from it): Rp/R★ 0.03389 +0.00180 −0.00145, i 86.25 +0.16 −0.22°, b 0.950 +0.007 −0.002, a/R★ 14.58 +0.56 −0.83 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the amplitude is not measured: K < 28640 m/s, mass < 250.3 M Jup (95%), e held.

![Kepler-975 c folded, Kepler](figures/Kepler-975_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-975 b, Kepler-975 c subtracted; 33,696 points over 220.276 d, white noise 12970 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.817915 d | 3138 | 4.77 | 6.217 | 6 | candidate |
| 8.87811 d | 3018 | 4.4 | 6.045 | 6 | candidate |
| 8.110375 d | 6314 | 1.03 | 5.812 | 6 | alias (single event: one transit carries 51% of the SNR²) |
| 1.26813 d | 1319 | 2.89 | 5.355 | 39 | alias (one transit deviates (epoch 172, 4.9σ; another planet's transit or a gap's edge?)) |
| 0.6185481 d | 1574 | 0.994 | 5.331 | 75 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-975 b, Kepler-975 c subtracted; 200,477 points over 1459.46 d, white noise 269.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.67751 d | 246.6 | 2.85 | 7.526 | 14 | threshold |
| 4.997378 d | 83.79 | 0.909 | 6.065 | 21 | residue |
| 13.12146 d | 71.62 | 2.98 | 5.926 | 98 | candidate |
| 1.616656 d | 84.05 | 0.278 | 5.873 | 62 | candidate |
| 0.5102647 d | 45.65 | 0.298 | 5.853 | 195 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

