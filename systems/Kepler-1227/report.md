# Kepler-1227

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006429812 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1227 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | folded (SNR 19.3) | — | 0.02371 +0.00118 −0.00115 | 89.45 +0.08 −0.09 | 0.875 +0.027 −0.040 | 90.70 +11.95 −9.78 | 4.213 +0.236 −0.204 | 562 +57 −53 | ok, 13 windows |

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455659.53156 ± 0.00333, P 94.2902057 ± 0.000745 d, 426 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1227 b folded, Kepler](figures/Kepler-1227_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1227 b subtracted; 64,543 points over 1459.45 d, white noise 193.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.29713 d | 111.2 | 1.44 | 5.896 | 43 | candidate |
| 19.62314 d | 101.4 | 1.18 | 5.835 | 24 | candidate |
| 18.39508 d | 102.8 | 1.06 | 5.721 | 12 | candidate |
| 0.7817772 d | 33.03 | 0.405 | 5.657 | 0 |  (0 transits with data) |
| 4.598704 d | 49.16 | 1.05 | 5.517 | 40 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

