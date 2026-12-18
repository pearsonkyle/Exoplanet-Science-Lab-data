# Kepler-1390

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 264508835 | 4 | 2 min | 72,429 | 2460313 to 2460584 |
| Kepler | kplr010880507 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-1390 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 161 | folded (SNR 11.2) | — | 0.01073 +0.00048 −0.00051 | 89.12 +0.57 −0.62 | 0.233 +0.149 −0.151 | 15.04 +0.53 −0.58 | 3.203 +0.120 −0.099 | 115 +10 −11 | ok, 156 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455691.64375 ± 0.00299, P 6.4802602 ± 0.0000459 d, 109 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1390 b folded, Kepler](figures/Kepler-1390_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1390 b subtracted; 72,070 points over 271.472 d, white noise 14640 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8940165 d | 1664 | 1.03 | 6.105 | 114 | alias |
| 1.192034 d | 1934 | 0.954 | 5.894 | 86 | candidate |
| 0.5959338 d | 1259 | 1.11 | 5.86 | 171 | alias |
| 6.093477 d | 5201 | 0.642 | 5.662 | 16 | unstable |
| 1.788017 d | 2264 | 0.932 | 5.659 | 58 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1390 b subtracted; 51,553 points over 1459.45 d, white noise 272.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.14106 d | 219.5 | 2.54 | 5.756 | 13 | candidate |
| 25.41185 d | 154 | 1.12 | 4.869 | 11 | candidate |
| 2.367067 d | 34.19 | 1.67 | 4.308 | 440 | candidate |
| 0.5163842 d | 34.23 | 0.314 | 3.998 | 0 |  (0 transits with data) |
| 11.89003 d | 52.82 | 2.62 | 3.713 | 89 |  |

![Periodogram, Kepler](figures/residual_kepler.svg)

