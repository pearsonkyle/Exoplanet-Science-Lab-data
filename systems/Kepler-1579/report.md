# Kepler-1579

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275571034 | 2 | 2 min | 36,409 | 2460507 to 2460559 |
| Kepler | kplr007826620 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1579 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 1562 | folded (SNR 13.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1681 transits folded at one period: T0 2455693.89357 ± 0.000854, P 0.8499077 ± 0.00000172 d, 109 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1579 b subtracted; 36,248 points over 52.6538 d, white noise 24050 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.54166 d | 15220 | 1.24 | 5.23 | 3 | candidate |
| 5.065041 d | 5655 | 2.05 | 5.138 | 10 | candidate |
| 1.129574 d | 7623 | 0.278 | 5.075 | 44 | candidate |
| 6.761604 d | 7886 | 1.46 | 4.931 | 7 | candidate |
| 3.378679 d | 4136 | 2.28 | 4.845 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1579 b subtracted; 64,603 points over 1459.45 d, white noise 404.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9776067 d | 20.44 | 8.19 | 6.872 | 1385 | residue (inconsistent depths: χ²/dof 1.2) |
| 0.9094939 d | 22.44 | 6.25 | 6.523 | 1488 | residue (inconsistent depths: χ²/dof 1.4) |
| 9.772605 d | 181.2 | 0.997 | 6.386 | 3 | candidate |
| 1.955391 d | 34.09 | 5.71 | 6.371 | 689 | candidate |
| 0.7516567 d | 28.59 | 2.52 | 5.418 | 1775 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

