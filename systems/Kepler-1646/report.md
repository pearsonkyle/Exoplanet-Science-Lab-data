# Kepler-1646

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158552258 | 9 | 2 min, 3 min | 144,567 | 2459391 to 2460533 |
| Kepler | kplr007350067 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1646 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.9) | — | — | — | — | — | — | — | not run |
| Kepler | 243 | folded (SNR 20.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 322 transits folded at one period: T0 2455695.09633 ± 0.000729, P 4.4855892 ± 0.00000777 d, 1640 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1646 b subtracted; 143,997 points over 1142.48 d, white noise 26310 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.56886 d | 18810 | 1.94 | 6.869 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 65.29669 d | 18870 | 1.94 | 6.854 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 86.85494 d | 12100 | 2.5 | 6.277 | 3 | alias (single event: one transit carries 57% of the SNR²) |
| 72.14332 d | 11920 | 2.29 | 6.174 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 18.64921 d | 16810 | 0.295 | 5.578 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1646 b subtracted; 64,265 points over 1459.45 d, white noise 811.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.74184 d | 2324 | 4.24 | 11.71 | 18 | threshold (secondary eclipse at phase 0.389, 85% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 3.511092 d | 286.9 | 6.79 | 8.044 | 384 | threshold (inconsistent depths: χ²/dof 1.5) |
| 7.024805 d | 306.6 | 11 | 7.664 | 193 | alias |
| 10.53944 d | 485.4 | 4.22 | 6.345 | 125 | candidate (inconsistent depths: χ²/dof 1.7) |
| 0.5138295 d | 299.5 | 0.142 | 4.399 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

