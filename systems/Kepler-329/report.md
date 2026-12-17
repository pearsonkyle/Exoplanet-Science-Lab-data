# Kepler-329

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268713285 | 2 | 2 min | 33,570 | 2460507 to 2460559 |
| Kepler | kplr008978528 | 18 | 29 min, 59 s | 168,601 | 2454965 to 2456424 |

## Kepler-329 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 170 | folded (SNR 17.5) | — | 0.02159 +0.00099 −0.00098 | 87.91 +0.18 −0.18 | 0.711 +0.034 −0.044 | 19.40 +0.77 −0.77 | 2.137 +0.084 −0.056 | 466 +44 −41 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 181 transits folded at one period: T0 2455695.65630 ± 0.00183, P 7.4163216 ± 0.0000323 d, 403 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-329 b folded, Kepler](figures/Kepler-329_b_kepler_fold.svg)

## Kepler-329 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.94) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 32.6) | — | 0.03023 +0.00075 −0.00079 | 89.37 +0.21 −0.17 | 0.401 +0.086 −0.123 | 36.06 +1.44 −1.43 | 3.749 +0.087 −0.079 | 914 +46 −47 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455697.84938 ± 0.00317, P 18.6846279 ± 0.000141 d, 934 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-329 c folded, Kepler](figures/Kepler-329_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-329 b, Kepler-329 c subtracted; 33,392 points over 52.6542 d, white noise 36350 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6016527 d | 9737 | 0.219 | 5.547 | 77 | candidate |
| 5.787555 d | 22500 | 0.326 | 5.327 | 9 | candidate |
| 2.301592 d | 7428 | 1.37 | 5.311 | 20 | candidate |
| 6.091554 d | 17370 | 0.606 | 5.226 | 8 | alias |
| 3.844291 d | 18210 | 0.345 | 5.139 | 12 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-329 b, Kepler-329 c subtracted; 168,056 points over 1459.46 d, white noise 543 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.91476 d | 399.2 | 0.978 | 5.913 | 3 | alias |
| 19.01099 d | 253.6 | 1.7 | 5.838 | 58 | residue |
| 5.533144 d | 245.8 | 0.416 | 5.374 | 12 | alias |
| 1.317536 d | 111.1 | 0.448 | 5.218 | 59 | alias |
| 1.196604 d | 91.73 | 0.598 | 5.217 | 66 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

