# Kepler-1075

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010329835 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1075 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 877 | folded (SNR 30.3) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 943 transits folded at one period: T0 2455694.48324 ± 0.00118, P 1.5237347 ± 0.00000425 d, 284 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1075 b subtracted; 64,584 points over 1459.45 d, white noise 409.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.24694 d | 302.3 | 0.794 | 6.19 | 0 |  (0 transits with data) |
| 78.39354 d | 409.2 | 1.38 | 6.14 | 13 | candidate |
| 0.6453702 d | 75.21 | 0.255 | 5.414 | 0 |  (0 transits with data) |
| 3.373691 d | 85.91 | 0.968 | 5.246 | 0 |  (0 transits with data) |
| 1.358824 d | 90.62 | 0.358 | 5.191 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

