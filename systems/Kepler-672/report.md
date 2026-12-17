# Kepler-672

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011507101 | 15 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-672 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 32 | folded (SNR 24) | — | 0.02312 +0.00071 −0.00063 | 89.56 +0.26 −0.24 | 0.395 +0.163 −0.223 | 52.19 +3.59 −4.83 | 5.293 +0.097 −0.092 | 534 +34 −29 | ok, 32 windows |

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455696.61632 ± 0.00469, P 38.3774850 ± 0.000427 d, 511 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-672 b folded, Kepler](figures/Kepler-672_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-672 b subtracted; 64,573 points over 1459.45 d, white noise 352.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.01806 d | 320.7 | 1.89 | 6.262 | 16 | candidate |
| 33.17202 d | 224 | 1.48 | 6.164 | 39 | candidate |
| 4.190707 d | 110.8 | 0.583 | 5.412 | 0 |  (0 transits with data) |
| 0.9641574 d | 73.24 | 0.31 | 5.368 | 0 |  (0 transits with data) |
| 12.26482 d | 141.5 | 1.03 | 5.359 | 8 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

