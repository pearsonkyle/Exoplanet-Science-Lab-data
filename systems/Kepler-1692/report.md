# Kepler-1692

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010064256 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1692 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 224 | folded (SNR 13.3) | — | 0.01003 +0.00039 −0.00037 | 89.41 +0.42 −0.56 | 0.159 +0.150 −0.111 | 15.44 +0.61 −0.61 | 2.920 +0.106 −0.120 | 101 +8 −7 | ok, 215 windows |

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455695.07627 ± 0.00251, P 5.9595850 ± 0.0000356 d, 96.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1692 b folded, Kepler](figures/Kepler-1692_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1692 b subtracted; 64,543 points over 1459.45 d, white noise 232.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.18517 d | 113.1 | 1.23 | 7.537 | 57 | threshold |
| 33.5751 d | 121.5 | 2.66 | 6.686 | 38 | candidate |
| 17.03819 d | 68.11 | 3.33 | 5.866 | 76 | candidate |
| 3.759014 d | 79.04 | 0.488 | 5.611 | 0 |  (0 transits with data) |
| 1.60082 d | 32.4 | 1.05 | 5.214 | 116 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

