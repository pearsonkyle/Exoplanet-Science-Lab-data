# Kepler-887

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122293639 | 8 | 30 min, 10 min, 2 min | 69,285 | 2458683 to 2460506 |
| Kepler | kplr004741126 | 18 | 29 min, 59 s | 106,265 | 2454954 to 2456424 |

## Kepler-887 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 26.8) | — | 0.01198 +0.00028 −0.00028 | 89.35 +0.38 −0.31 | 0.277 +0.122 −0.157 | 24.57 +0.80 −0.91 | 6.155 +0.118 −0.111 | 144 +7 −7 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455694.76311 ± 0.00538, P 20.4222816 ± 0.000259 d, 139 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.680 +0.062 −0.071 g/cm³, every a/R★ from it): Rp/R★ 0.01196 +0.00028 −0.00026, i 89.39 +0.32 −0.30°, b 0.266 +0.115 −0.136, a/R★ 24.66 +0.73 −0.89 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the amplitude is not measured: K < 12700 m/s, mass < 207.9 M Jup (95%), e held.

![Kepler-887 b folded, Kepler](figures/Kepler-887_b_kepler_fold.svg)

## Kepler-887 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 165 | folded (SNR 13.8) | — | 0.00781 +0.00033 −0.00033 | 87.91 +0.70 −0.49 | 0.465 +0.092 −0.144 | 12.74 +0.53 −0.55 | 4.102 +0.203 −0.174 | 61 +5 −5 | ok, 163 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 184 transits folded at one period: T0 2455689.26252 ± 0.00336, P 7.6385274 ± 0.0000604 d, 57.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.680 +0.062 −0.071 g/cm³, every a/R★ from it): Rp/R★ 0.00755 +0.00035 −0.00041, i 88.48 +0.88 −0.69°, b 0.335 +0.152 −0.191, a/R★ 12.80 +0.38 −0.46 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the amplitude is not measured: K < 11540 m/s, mass < 133.9 M Jup (95%), e held.

![Kepler-887 c folded, Kepler](figures/Kepler-887_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-887 b, Kepler-887 c subtracted; 68,912 points over 1822.93 d, white noise 4813 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.93847 d | 4473 | 4.25 | 7.05 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 69.70386 d | 4456 | 4.24 | 7.038 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 64.26646 d | 3057 | 3.88 | 6.932 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 94.44813 d | 2936 | 3.91 | 6.536 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 47.63244 d | 2775 | 3.88 | 6.268 | 4 | candidate (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-887 b, Kepler-887 c subtracted; 105,980 points over 1470.42 d, white noise 129.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.43898 d | 25.47 | 0.563 | 5.437 | 22 | candidate |
| 4.483201 d | 34.64 | 0.865 | 5.248 | 7 | alias |
| 1.763527 d | 22.7 | 0.793 | 5.21 | 18 | alias |
| 4.20544 d | 29.91 | 1.05 | 5.102 | 46 | alias |
| 0.877914 d | 18.94 | 0.531 | 5.021 | 35 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

