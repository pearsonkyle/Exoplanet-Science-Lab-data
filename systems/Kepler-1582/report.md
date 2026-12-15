# Kepler-1582

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122065885 | 6 | 30 min, 2 min | 91,403 | 2458683 to 2460506 |
| Kepler | kplr005868793 | 4 | 29 min | 16,214 | 2455372 to 2455739 |

## Kepler-1582 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 4.4) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 13.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455553.56538 ± 0.000897, P 4.8381710 ± 0.000041 d, 1400 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1582 b subtracted; 91,050 points over 1822.91 d, white noise 45390 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.95805 d | 40800 | 1.13 | 7.237 | 2 | candidate |
| 81.53281 d | 42270 | 1.13 | 7.027 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 12.68568 d | 16820 | 1.15 | 6.643 | 10 | candidate |
| 42.25805 d | 43550 | 0.624 | 6.478 | 3 | candidate |
| 10.68209 d | 12560 | 1.08 | 5.608 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1582 b subtracted; 16,145 points over 366.415 d, white noise 1159 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.545731 d | 766.2 | 0.461 | 5.653 | 0 |  (0 transits with data) |
| 1.872727 d | 746.9 | 0.257 | 5.616 | 0 |  (0 transits with data) |
| 4.222269 d | 685.3 | 0.673 | 5.462 | 0 |  (0 transits with data) |
| 10.83547 d | 878.8 | 1 | 5.411 | 1 |  (1 transit with data) |
| 1.851143 d | 538.4 | 0.442 | 5.341 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

