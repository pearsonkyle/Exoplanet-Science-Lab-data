# Kepler-1037

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272282253 | 7 | 2 min | 123,300 | 2459420 to 2460559 |
| Kepler | kplr010153855 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1037 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 160 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 995 | folded (SNR 31.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1075 transits folded at one period: T0 2455694.28376 ± 0.000883, P 1.0637871 ± 0.00000223 d, 209 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1037 b subtracted; 122,779 points over 1139.21 d, white noise 12740 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.35091 d | 9465 | 2.23 | 6.638 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 5.123553 d | 4291 | 0.496 | 6.453 | 34 | candidate |
| 0.8835791 d | 1990 | 0.363 | 6.213 | 195 | candidate |
| 16.46304 d | 4376 | 1.07 | 5.617 | 12 | candidate |
| 9.263169 d | 3484 | 0.794 | 4.959 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1037 b subtracted; 51,540 points over 1459.45 d, white noise 234.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.167638 d | 124.3 | 6.75 | 25.21 | 921 | threshold (inconsistent depths: χ²/dof 1.9) |
| 1.293969 d | 78.84 | 12.5 | 20.31 | 839 | threshold (inconsistent depths: χ²/dof 1.5) |
| 0.9031497 d | 71.99 | 9.41 | 19.25 | 1205 | threshold (inconsistent depths: χ²/dof 1.8) |
| 2.335268 d | 122.2 | 7.12 | 17.99 | 465 | alias (inconsistent depths: χ²/dof 1.9; secondary eclipse at phase 0.487, 98% of the transit's depth (SNR 17.3): a companion that bright is a star (eclipsing binary)) |
| 3.502793 d | 139.9 | 5.83 | 15.54 | 308 | alias (inconsistent depths: χ²/dof 1.9; secondary eclipse at phase 0.335, 90% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

