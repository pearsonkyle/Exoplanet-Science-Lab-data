# Kepler-1937

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122597057 | 4 | 2 min | 72,117 | 2460313 to 2460559 |
| Kepler | kplr005530112 | 1 | 29 min | 4,441 | 2455740 to 2455833 |

## Kepler-1937 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | folded (SNR 17.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 10 transits folded at one period: T0 2455788.36901 ± 0.00169, P 9.6883530 ± 0.000608 d, 615 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1937 b subtracted; 71,738 points over 246.344 d, white noise 11140 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.59686 d | 5193 | 1.62 | 6.404 | 6 | alias |
| 22.13584 d | 5314 | 1.44 | 5.863 | 5 | candidate |
| 1.823133 d | 1978 | 0.821 | 5.572 | 55 | candidate |
| 2.954501 d | 1912 | 1.12 | 4.914 | 35 | alias |
| 4.97787 d | 2261 | 1.38 | 4.883 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1937 b subtracted; 4,426 points over 93.3611 d, white noise 192.3 ppm; periods 0.5 to 46.681 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.01828 d | 236.1 | 1.85 | 5.771 | 7 | candidate |
| 2.119482 d | 197.8 | 0.393 | 5.322 | 0 |  (0 transits with data) |
| 1.827541 d | 138.6 | 0.685 | 5.269 | 0 |  (0 transits with data) |
| 4.002044 d | 148.3 | 1.24 | 5.194 | 11 | alias |
| 9.891423 d | 221.5 | 1.3 | 5.118 | 6 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

