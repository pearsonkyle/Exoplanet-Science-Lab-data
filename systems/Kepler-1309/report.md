# Kepler-1309

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005562090 | 19 | 29 min, 59 s | 405,896 | 2455003 to 2456391 |

## Kepler-1309 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 39 | folded (SNR 12.2) | — | 0.02670 +0.00132 −0.00138 | 89.07 +0.12 −0.13 | 0.766 +0.053 −0.059 | 46.93 +3.61 −3.04 | 3.211 +0.168 −0.242 | 713 +72 −72 | ok, 38 windows |

Kepler: too shallow to time transit by transit; all 45 transits folded at one period: T0 2455697.90201 ± 0.00237, P 28.8432146 ± 0.00017 d, 606 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1309 b folded, Kepler](figures/Kepler-1309_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1309 b subtracted; 404,890 points over 1388.16 d, white noise 655.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.9537 d | 473.4 | 0.843 | 6.212 | 12 | candidate |
| 11.25094 d | 290 | 1.01 | 5.79 | 30 | candidate |
| 0.9557739 d | 162.8 | 0.274 | 5.731 | 259 | candidate |
| 7.25698 d | 311.2 | 0.543 | 5.557 | 34 | alias |
| 2.794049 d | 138.1 | 0.997 | 5.422 | 98 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

