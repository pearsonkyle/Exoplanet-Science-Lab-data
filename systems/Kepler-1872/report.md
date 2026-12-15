# Kepler-1872

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123230993 | 3 | 2 min | 47,471 | 2460313 to 2460533 |
| Kepler | kplr007659389 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1872 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 299 | folded (SNR 23.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 320 transits folded at one period: T0 2455803.07278 ± 0.00128, P 3.8259026 ± 0.0000137 d, 690 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1872 b subtracted; 47,166 points over 220.277 d, white noise 47600 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.67566 d | 28920 | 1.78 | 6.529 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 15.48039 d | 26360 | 1.06 | 6.469 | 6 | candidate (single event: one transit carries 55% of the SNR²) |
| 16.72558 d | 29520 | 1.06 | 5.826 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 30.37781 d | 23260 | 2.04 | 5.691 | 3 | candidate |
| 1.336269 d | 7603 | 1.09 | 5.57 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1872 b subtracted; 54,801 points over 1238.54 d, white noise 716.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.9865 d | 430.9 | 6.37 | 6.798 | 13 | candidate (inconsistent depths: χ²/dof 6.7) |
| 53.48512 d | 316.6 | 6.63 | 6.238 | 21 | candidate |
| 10.50272 d | 218.6 | 2.42 | 5.688 | 106 | candidate |
| 7.471765 d | 212 | 1.76 | 5.563 | 148 | candidate |
| 3.729577 d | 191.7 | 1.01 | 5.435 | 20 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

