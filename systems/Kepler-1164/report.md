# Kepler-1164

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121275496 | 2 | 2 min | 34,551 | 2460480 to 2460533 |
| Kepler | kplr003734418 | 18 | 29 min, 59 s | 163,743 | 2454965 to 2456424 |

## Kepler-1164 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 1.49) | — | — | — | — | — | — | — | not run |
| Kepler | 314 | folded (SNR 20.2) | — | 0.01229 +0.00054 −0.00054 | 88.51 +0.84 −0.67 | 0.330 +0.144 −0.186 | 12.71 +0.39 −0.38 | 2.280 +0.093 −0.127 | 151 +14 −13 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 339 transits folded at one period: T0 2455694.23170 ± 0.00172, P 3.9759939 ± 0.0000162 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1164 b folded, Kepler](figures/Kepler-1164_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1164 b subtracted; 34,346 points over 53.2488 d, white noise 12370 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.76054 d | 11160 | 0.452 | 6.426 | 5 | alias |
| 5.381526 d | 6764 | 0.604 | 6.048 | 9 | candidate |
| 1.064416 d | 4275 | 0.28 | 5.775 | 44 | candidate |
| 5.49032 d | 5236 | 0.856 | 5.544 | 9 | candidate |
| 3.040684 d | 4297 | 0.648 | 5.512 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1164 b subtracted; 163,092 points over 1459.45 d, white noise 223.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.5207 d | 253.4 | 7.07 | 13.11 | 17 | threshold (inconsistent depths: χ²/dof 5.0; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (326 and 190 ppm): an eclipsing binary at 159.0414 d?; secondary eclipse at phase 0.354, 95% of the transit's depth (SNR 11.6): a companion that bright is a star (eclipsing binary)) |
| 67.6269 d | 263.5 | 5.16 | 12.3 | 19 | threshold (inconsistent depths: χ²/dof 5.7; secondary eclipse at phase 0.175, 74% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 91.48796 d | 192 | 8.75 | 10.87 | 15 | threshold (inconsistent depths: χ²/dof 3.8; secondary eclipse at phase 0.869, 84% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 0.8549983 d | 21.43 | 7.2 | 10.47 | 1474 | threshold (inconsistent depths: χ²/dof 2.2) |
| 1.089181 d | 27.68 | 5.51 | 10.22 | 1150 | threshold (inconsistent depths: χ²/dof 2.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

