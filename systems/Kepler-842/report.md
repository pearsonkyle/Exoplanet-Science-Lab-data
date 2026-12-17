# Kepler-842

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 424815179 | 2 | 2 min | 33,373 | 2460507 to 2460559 |
| Kepler | kplr011611600 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-842 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 1094 | folded (SNR 59) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1174 transits folded at one period: T0 2455694.54236 ± 0.00129, P 1.2195672 ± 0.00000374 d, 419 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-842 b subtracted; 33,212 points over 52.654 d, white noise 19560 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6104898 d | 4905 | 0.234 | 5.288 | 76 | alias |
| 1.799223 d | 2236 | 3.01 | 5.125 | 27 | candidate |
| 0.6976316 d | 3327 | 0.532 | 5.069 | 68 | candidate |
| 0.7593633 d | 4766 | 0.276 | 4.991 | 61 | candidate |
| 13.22467 d | 8451 | 1.57 | 4.863 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-842 b subtracted; 64,575 points over 1459.45 d, white noise 358.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.98879 d | 202.5 | 0.823 | 6.129 | 0 |  (0 transits with data) |
| 1.066675 d | 91.39 | 0.22 | 5.349 | 0 |  (0 transits with data) |
| 0.9143048 d | 73.32 | 0.27 | 5.156 | 0 |  (0 transits with data) |
| 4.245225 d | 72.38 | 1.17 | 4.942 | 121 | alias |
| 0.9024373 d | 58.69 | 0.379 | 4.888 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

