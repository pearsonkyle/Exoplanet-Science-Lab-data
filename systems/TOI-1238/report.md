# TOI-1238

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 153951307 | 8 | 2 min | 123,731 | 2458683 to 2460395 |

## TOI-1238 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 228 | folded (SNR 13.8) | — | 0.01982 +0.00087 −0.00088 | 84.35 +1.84 −1.31 | 0.479 +0.096 −0.149 | 4.85 +0.19 −0.17 | 1.096 +0.057 −0.055 | 393 +35 −34 | ok, 228 windows |

TESS: too shallow to time transit by transit; all 273 transits folded at one period: T0 2459538.90728 ± 0.000899, P 0.7645832 ± 0.00000139 d, 395 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.587 +0.366 −0.317 g/cm³, every a/R★ from it): Rp/R★ 0.02016 +0.00135 −0.00136, i 87.00 +1.98 −2.14°, b 0.252 +0.176 −0.166, a/R★ 4.80 +0.16 −0.15.

**Transits and velocities in one fit** (43 velocities: CARMENES VIS, 43): the amplitude is not measured: K < 13.56 m/s, mass < 0.03304 M Jup (95%), e 0.304 +0.358 −0.209 (consistent with zero: under 0.723 at 95%). The catalogue: K 3.74 m/s, 0.01183028 M Jup, e 0.25. Also fitted as velocity signals: TOI-1238 c (K 5.9 m/s).

![TOI-1238 b folded, TESS](figures/TOI-1238_b_tess_fold.svg)

## TOI-1238 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | folded (SNR 23.8) | — | 0.03490 +0.00089 −0.00091 | 87.49 +0.34 −0.31 | 0.559 +0.050 −0.058 | 12.79 +0.43 −0.47 | 1.717 +0.040 −0.038 | 1218 +63 −63 | ok, 55 windows |

TESS: too shallow to time transit by transit; all 70 transits folded at one period: T0 2459537.63132 ± 0.00144, P 3.2947623 ± 0.00000957 d, 1160 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.587 +0.366 −0.317 g/cm³, every a/R★ from it): Rp/R★ 0.03503 +0.00122 −0.00117, i 87.53 +0.37 −0.28°, b 0.549 +0.050 −0.073, a/R★ 12.72 +0.42 −0.39.

**Transits and velocities in one fit** (45 velocities: CARMENES VIS, 45): the amplitude is not measured: K < 9.759 m/s, mass < 0.04792 M Jup (95%), e 0.222 +0.194 −0.144 (consistent with zero: under 0.599 at 95%). The catalogue: K 5.1 m/s, 0.02617765 M Jup, e 0.15. Also fitted as velocity signals: TOI-1238 b (K 5.5 m/s).

![TOI-1238 c folded, TESS](figures/TOI-1238_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1238 b, TOI-1238 c subtracted; 123,239 points over 1711.39 d, white noise 1984 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.54776 d | 1192 | 3.23 | 6.541 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 58.39862 d | 1147 | 3.5 | 6.54 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 94.89111 d | 1168 | 3.5 | 6.51 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 34.40245 d | 910.8 | 1.91 | 6.016 | 5 | candidate |
| 5.63512 d | 388.8 | 1.02 | 5.021 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

