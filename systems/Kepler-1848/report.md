# Kepler-1848

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268712158 | 9 | 30 min, 10 min, 2 min | 84,599 | 2458683 to 2460559 |
| Kepler | kplr009177629 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1848 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 236 | folded (SNR 20.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 260 transits folded at one period: T0 2455695.34875 ± 0.000981, P 5.6040308 ± 0.000013 d, 179 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1848 b subtracted; 84,168 points over 1875.84 d, white noise 4869 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.2097 d | 6589 | 3.3 | 7.141 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 97.10414 d | 6587 | 3.3 | 7.137 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 92.95757 d | 7649 | 1.2 | 6.999 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 34.18285 d | 2888 | 3.03 | 6.762 | 6 | candidate (single event: one transit carries 56% of the SNR²) |
| 99.13897 d | 5205 | 1.55 | 6.695 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1848 b subtracted; 64,570 points over 1459.45 d, white noise 181.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.20299 d | 149.3 | 2.84 | 6.552 | 14 | candidate |
| 2.086418 d | 65.97 | 0.287 | 6.331 | 0 |  (0 transits with data) |
| 13.84111 d | 80.32 | 1.28 | 6.093 | 56 | candidate |
| 2.527939 d | 68.47 | 0.298 | 5.876 | 0 |  (0 transits with data) |
| 2.010594 d | 46.62 | 0.464 | 5.658 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

