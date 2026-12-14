# Kepler-1107

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004055304 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1107 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2314 | folded (SNR 53.3) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 2494 transits folded at one period: T0 2455694.44076 ± 0.00097, P 0.5710383 ± 0.00000131 d, 195 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1107 b subtracted; 64,550 points over 1459.45 d, white noise 223.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6102509 d | 72.88 | 5.62 | 20.7 | 2202 | unstable (inconsistent depths: χ²/dof 1.4) |
| 0.5898212 d | 61.43 | 6.59 | 19.95 | 2286 | unstable (inconsistent depths: χ²/dof 1.7) |
| 0.5534123 d | 70.04 | 4.83 | 18.73 | 2427 | unstable (inconsistent depths: χ²/dof 1.6) |
| 0.5365755 d | 67.39 | 4.96 | 18.68 | 2504 | unstable (inconsistent depths: χ²/dof 1.5) |
| 1.220518 d | 77.21 | 5.49 | 15.27 | 1103 | alias (inconsistent depths: χ²/dof 1.4; secondary eclipse at phase 0.531, 83% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

