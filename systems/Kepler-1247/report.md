# Kepler-1247

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009837685 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1247 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 86 | folded (SNR 19.4) | — | 0.02852 +0.00096 −0.00099 | 88.39 +0.19 −0.17 | 0.794 +0.031 −0.040 | 28.23 +2.23 −1.81 | 2.417 +0.077 −0.059 | 813 +55 −56 | ok, 79 windows |

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455804.96062 ± 0.00199, P 13.7121305 ± 0.0000765 d, 655 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1247 b folded, Kepler](figures/Kepler-1247_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1247 b subtracted; 54,796 points over 1238.54 d, white noise 590.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.24291 d | 515.5 | 1.85 | 5.754 | 14 | candidate |
| 2.918211 d | 160.7 | 0.718 | 5.721 | 0 |  (0 transits with data) |
| 11.67283 d | 317.6 | 0.685 | 5.574 | 0 |  (0 transits with data) |
| 5.836393 d | 230.4 | 0.59 | 5.245 | 0 |  (0 transits with data) |
| 2.610316 d | 130.4 | 0.783 | 5.143 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

