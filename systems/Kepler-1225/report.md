# Kepler-1225

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005007345 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1225 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 186 | folded (SNR 19.4) | — | 0.01240 +0.00107 −0.00094 | 87.17 +1.59 −1.37 | 0.731 +0.118 −0.318 | 14.84 +4.39 −3.28 | 2.537 +0.173 −0.161 | 154 +28 −22 | ok, 65 windows |

Kepler: too shallow to time transit by transit; all 207 transits folded at one period: T0 2455693.50922 ± 0.00196, P 7.0107699 ± 0.0000326 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1225 b folded, Kepler](figures/Kepler-1225_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1225 b subtracted; 64,569 points over 1459.45 d, white noise 248.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.07187 d | 120.6 | 1.69 | 5.704 | 49 | candidate |
| 1.911463 d | 56.17 | 0.506 | 5.353 | 0 |  (0 transits with data) |
| 0.6068721 d | 32.78 | 0.437 | 5.145 | 0 |  (0 transits with data) |
| 1.604696 d | 44.46 | 0.611 | 5.094 | 0 |  (0 transits with data) |
| 1.688616 d | 36.65 | 0.9 | 4.949 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

