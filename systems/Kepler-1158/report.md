# Kepler-1158

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137557778 | 9 | 30 min, 10 min, 2 min | 89,200 | 2458683 to 2460559 |
| Kepler | kplr006206214 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1158 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 9.63) | — | 0.05139 +0.03635 −0.02805 | 84.05 +2.78 −2.47 | 1.419 +0.688 −0.589 | 13.78 +3.83 −2.12 | 0.000 +4.557 −0.000 | 2641 +5057 −2097 | ok, 17 windows |
| Kepler | 98 | folded (SNR 19) | — | 0.01145 +0.00081 −0.00078 | 86.96 +1.30 −1.12 | 0.779 +0.091 −0.195 | 14.72 +4.47 −2.72 | 4.474 +0.198 −0.184 | 131 +19 −17 | ok, 97 windows |

TESS: too shallow to time transit by transit; all 22 transits folded at one period: T0 2459619.99236 ± 0.00913, P 13.5345134 ± 0.000228 d, 3000 ppm in the fold.

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455693.75383 ± 0.00367, P 13.5395252 ± 0.000118 d, 117 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![Kepler-1158 b folded, TESS](figures/Kepler-1158_b_tess_fold.svg)

![Kepler-1158 b folded, Kepler](figures/Kepler-1158_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1158 b subtracted; 88,734 points over 1875.84 d, white noise 5804 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Listed: 0.6330949 d (11370 ppm, SNR 20.49, 370 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.064689 d | 3500 | 11.7 | 26.76 | 47 | alias (inconsistent depths: χ²/dof 20.9; secondary eclipse at phase 0.624, 92% of the transit's depth (SNR 24.4): a companion that bright is a star (eclipsing binary)) |
| 5.381289 d | 3479 | 11.9 | 25.14 | 43 | alias (inconsistent depths: χ²/dof 22.4; secondary eclipse at phase 0.353, 87% of the transit's depth (SNR 22.7): a companion that bright is a star (eclipsing binary)) |
| 6.014469 d | 3428 | 12.3 | 24.32 | 41 | alias (inconsistent depths: χ²/dof 21.6; secondary eclipse at phase 0.156, 96% of the transit's depth (SNR 23.2): a companion that bright is a star (eclipsing binary)) |
| 5.697984 d | 3344 | 12 | 24.26 | 43 | alias (inconsistent depths: χ²/dof 21.1; secondary eclipse at phase 0.220, 100% of the transit's depth (SNR 24.4): a companion that bright is a star (eclipsing binary)) |
| 6.330859 d | 3442 | 11.5 | 23.71 | 39 | alias (inconsistent depths: χ²/dof 21.2; secondary eclipse at phase 0.794, 81% of the transit's depth (SNR 18.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1158 b subtracted; 64,588 points over 1459.45 d, white noise 150.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.71826 d | 52.3 | 4.56 | 6.23 | 48 | candidate |
| 40.87318 d | 39.34 | 11.8 | 6.113 | 32 | candidate |
| 8.538918 d | 57.02 | 1.08 | 5.906 | 34 | candidate |
| 7.448133 d | 55.35 | 0.996 | 5.862 | 6 | candidate |
| 11.50641 d | 51.77 | 1.64 | 5.783 | 115 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

