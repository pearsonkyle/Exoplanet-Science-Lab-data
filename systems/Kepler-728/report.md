# Kepler-728

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008883593 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-728 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 238 | folded (SNR 71.4) | — | 0.03095 +0.00055 −0.00042 | 89.19 +0.58 −0.75 | 0.178 +0.150 −0.126 | 12.51 +0.22 −0.44 | 3.559 +0.036 −0.038 | 958 +35 −26 | ok, 236 windows |

Kepler: too shallow to time transit by transit; all 252 transits folded at one period: T0 2455697.11599 ± 0.003, P 5.7434713 ± 0.0000409 d, 1040 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-728 b folded, Kepler](figures/Kepler-728_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-728 b subtracted; 64,596 points over 1459.45 d, white noise 518.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.97911 d | 271 | 1.42 | 6.059 | 57 | candidate |
| 7.580733 d | 190.3 | 0.844 | 5.772 | 0 |  (0 transits with data) |
| 0.8571944 d | 37.57 | 2.27 | 5.399 | 1560 | alias |
| 5.41003 d | 166.9 | 0.695 | 5.295 | 0 |  (0 transits with data) |
| 4.771937 d | 148 | 0.787 | 5.289 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

