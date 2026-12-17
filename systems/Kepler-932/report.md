# Kepler-932

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272715773 | 4 | 2 min | 74,625 | 2460313 to 2460559 |
| Kepler | kplr007626370 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-932 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 696 | folded (SNR 51.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 748 transits folded at one period: T0 2455694.95201 ± 0.0016, P 1.9214353 ± 0.00000728 d, 229 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-932 b subtracted; 74,313 points over 246.344 d, white noise 10940 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.543925 d | 4117 | 0.6 | 5.75 | 18 | candidate |
| 4.388926 d | 3721 | 0.559 | 5.728 | 23 | candidate |
| 3.108021 d | 2426 | 0.917 | 5.709 | 33 | candidate |
| 2.525076 d | 2054 | 0.93 | 5.388 | 41 | candidate |
| 2.602911 d | 2937 | 0.455 | 5.299 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-932 b subtracted; 64,582 points over 1459.45 d, white noise 196.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.37733 d | 113.5 | 1.11 | 6.122 | 17 | candidate |
| 2.648067 d | 40.38 | 1.02 | 5.872 | 40 | candidate |
| 1.061959 d | 28.39 | 0.699 | 5.423 | 0 |  (0 transits with data) |
| 2.016282 d | 40.57 | 0.623 | 5.304 | 0 |  (0 transits with data) |
| 0.9834352 d | 33.97 | 0.435 | 5.289 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

