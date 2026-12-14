# Kepler-1161

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009112931 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1161 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 106 | folded (SNR 27.7) | — | 0.03026 +0.00074 −0.00068 | 89.61 +0.25 −0.29 | 0.206 +0.138 −0.128 | 29.88 +0.76 −1.06 | 2.758 +0.046 −0.055 | 916 +46 −41 | ok, 103 windows |

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455805.74422 ± 0.0023, P 10.7125308 ± 0.0000689 d, 962 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1161 b folded, Kepler](figures/Kepler-1161_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1161 b subtracted; 54,803 points over 1238.54 d, white noise 727.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.883913 d | 244.3 | 0.828 | 6.568 | 0 |  (0 transits with data) |
| 77.41323 d | 699.9 | 1.75 | 6.285 | 14 | candidate |
| 2.528717 d | 310.2 | 0.294 | 6.095 | 0 |  (0 transits with data) |
| 7.767788 d | 308.7 | 0.885 | 6.075 | 0 |  (0 transits with data) |
| 6.237566 d | 394.9 | 0.445 | 6.049 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

