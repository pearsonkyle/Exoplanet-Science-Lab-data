# Kepler-1833

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159520040 | 8 | 30 min, 10 min, 2 min | 76,891 | 2458711 to 2460533 |
| Kepler | kplr009086251 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1833 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 194 | folded (SNR 17.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 211 transits folded at one period: T0 2455688.30842 ± 0.00137, P 6.8921487 ± 0.0000223 d, 73.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1833 b subtracted; 76,404 points over 1821.75 d, white noise 3357 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.75193 d | 2018 | 3.91 | 7.77 | 3 | candidate |
| 44.50129 d | 2012 | 3.91 | 7.747 | 3 | alias |
| 97.56514 d | 3869 | 1.99 | 6.964 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 43.34035 d | 2168 | 2.79 | 6.695 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 33.37928 d | 1299 | 3.9 | 6.633 | 5 | alias (odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (648 and 1869 ppm): an eclipsing binary at 66.7586 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1833 b subtracted; 65,032 points over 1470.42 d, white noise 90.75 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.66518 d | 99.6 | 1.78 | 6.782 | 14 | candidate |
| 57.62999 d | 56.68 | 3.38 | 6.584 | 23 | candidate |
| 3.756979 d | 14.33 | 2.31 | 5.577 | 362 | candidate |
| 1.031901 d | 12.33 | 0.816 | 5.469 | 0 |  (0 transits with data) |
| 3.96769 d | 20.68 | 1.13 | 5.455 | 95 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

