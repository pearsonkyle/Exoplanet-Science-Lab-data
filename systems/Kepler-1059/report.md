# Kepler-1059

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121943952 | 2 | 2 min | 32,464 | 2460480 to 2460559 |
| Kepler | kplr006356207 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1059 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 305 | folded (SNR 28.1) | — | 0.02096 +0.00137 −0.00126 | 87.84 +1.09 −0.84 | 0.497 +0.153 −0.240 | 13.11 +0.99 −0.87 | 1.942 +0.153 −0.167 | 439 +60 −51 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 325 transits folded at one period: T0 2455804.76295 ± 0.00165, P 3.7641729 ± 0.0000173 d, 442 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1059 b folded, Kepler](figures/Kepler-1059_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1059 b subtracted; 32,286 points over 79.3179 d, white noise 39130 ppm; periods 0.5 to 30.962 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9872671 d | 20150 | 0.15 | 6.609 | 44 | candidate |
| 1.063725 d | 13060 | 0.291 | 5.875 | 43 | candidate |
| 2.401338 d | 10580 | 0.977 | 5.812 | 20 | candidate |
| 0.5176175 d | 9282 | 0.245 | 5.366 | 84 | candidate |
| 2.722472 d | 14010 | 0.547 | 5.315 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1059 b subtracted; 54,790 points over 1238.54 d, white noise 470.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.276 d | 427.2 | 2.22 | 6.886 | 16 | candidate |
| 3.135522 d | 149.9 | 0.762 | 6.57 | 0 |  (0 transits with data) |
| 18.80787 d | 149.2 | 4.7 | 6.569 | 59 | candidate |
| 4.712451 d | 68.49 | 4.36 | 5.952 | 244 | candidate (one transit deviates (epoch 3, 6.5σ; another planet's transit or a gap's edge?)) |
| 2.053092 d | 68.94 | 1.81 | 5.74 | 544 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

