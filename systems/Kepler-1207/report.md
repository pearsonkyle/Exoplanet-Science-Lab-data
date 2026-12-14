# Kepler-1207

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27390527 | 6 | 2 min | 101,093 | 2460313 to 2460584 |
| Kepler | kplr011461844 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1207 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 14.1) | — | 0.01209 +0.00050 −0.00050 | 89.12 +0.60 −0.68 | 0.357 +0.209 −0.237 | 23.21 +1.49 −2.63 | 4.272 +0.121 −0.170 | 146 +12 −12 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455697.35036 ± 0.00352, P 13.6823712 ± 0.000114 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1207 b folded, Kepler](figures/Kepler-1207_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1207 b subtracted; 100,558 points over 271.472 d, white noise 14210 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.243726 d | 3584 | 0.493 | 5.352 | 35 | candidate |
| 2.512064 d | 1678 | 1.39 | 5.235 | 56 | candidate |
| 3.609193 d | 2029 | 1.14 | 4.895 | 40 | candidate |
| 4.765578 d | 2439 | 1.06 | 4.827 | 28 | alias |
| 18.02441 d | 3199 | 2.8 | 4.732 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1207 b subtracted; 64,542 points over 1459.45 d, white noise 248.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.355791 d | 76.28 | 0.56 | 5.84 | 0 |  (0 transits with data) |
| 8.708792 d | 75.23 | 1.29 | 5.506 | 95 | candidate |
| 1.963202 d | 35.49 | 1.28 | 5.43 | 412 | candidate |
| 3.083828 d | 53 | 0.845 | 5.255 | 0 |  (0 transits with data) |
| 3.748847 d | 52.59 | 0.978 | 5.062 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

