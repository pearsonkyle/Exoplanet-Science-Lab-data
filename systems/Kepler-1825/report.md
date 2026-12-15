# Kepler-1825

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63282889 | 4 | 2 min | 72,712 | 2460313 to 2460559 |
| Kepler | kplr007120108 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1825 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 97 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 999 | folded (SNR 35) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1393 transits folded at one period: T0 2455694.04117 ± 0.000841, P 1.0258602 ± 0.00000205 d, 201 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1825 b subtracted; 72,353 points over 246.344 d, white noise 12090 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.183 d | 5481 | 1.13 | 6.142 | 7 | candidate |
| 9.188919 d | 1965 | 3.73 | 5.276 | 12 | candidate |
| 1.512128 d | 2728 | 0.345 | 5.228 | 66 | candidate |
| 3.844027 d | 2704 | 0.764 | 5.035 | 28 | candidate |
| 3.73896 d | 3885 | 0.339 | 4.647 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1825 b subtracted; 64,579 points over 1459.45 d, white noise 235.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.170827 d | 27.95 | 2.84 | 5.676 | 617 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.8392094 d | 45.01 | 0.359 | 5.33 | 0 |  (0 transits with data) |
| 2.517695 d | 35.68 | 1.76 | 5.279 | 519 | candidate |
| 4.341628 d | 36.33 | 2.91 | 5.278 | 307 | alias |
| 1.101396 d | 23.36 | 1.66 | 5.069 | 1172 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

