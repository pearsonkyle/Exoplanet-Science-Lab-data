# Kepler-941

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010214162 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-941 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 67 | folded (SNR 26.4) | — | 0.02341 +0.00055 −0.00053 | 89.75 +0.17 −0.23 | 0.139 +0.118 −0.094 | 31.29 +0.67 −0.81 | 4.296 +0.081 −0.078 | 548 +26 −24 | ok, 67 windows |

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455800.75234 ± 0.00362, P 17.4239223 ± 0.000177 d, 579 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-941 b folded, Kepler](figures/Kepler-941_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-941 b subtracted; 54,776 points over 1238.54 d, white noise 460.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.726284 d | 208 | 0.304 | 6.464 | 0 |  (0 transits with data) |
| 2.560129 d | 119.6 | 0.655 | 5.603 | 0 |  (0 transits with data) |
| 2.044703 d | 85.3 | 0.954 | 5.381 | 0 |  (0 transits with data) |
| 0.5310995 d | 83.73 | 0.253 | 5.336 | 0 |  (0 transits with data) |
| 13.62075 d | 204.5 | 1.04 | 5.17 | 6 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

