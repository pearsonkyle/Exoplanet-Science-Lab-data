# Kepler-821

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120573482 | 2 | 2 min | 34,549 | 2460480 to 2460533 |
| Kepler | kplr004243911 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-821 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 703 | folded (SNR 27.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 747 transits folded at one period: T0 2455694.32128 ± 0.00153, P 1.9227948 ± 0.00000701 d, 210 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-821 b subtracted; 34,341 points over 53.2487 d, white noise 21500 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.73876 d | 16490 | 0.807 | 5.371 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 13.50016 d | 6334 | 3.99 | 5.063 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 0.7777751 d | 4442 | 0.425 | 4.945 | 61 | candidate |
| 1.492858 d | 5303 | 0.565 | 4.842 | 32 | candidate |
| 1.26794 d | 4032 | 0.778 | 4.792 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-821 b subtracted; 64,569 points over 1459.45 d, white noise 339.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.93816 d | 157.6 | 2.81 | 5.818 | 36 | candidate |
| 2.210856 d | 74.6 | 0.569 | 5.163 | 0 |  (0 transits with data) |
| 2.046092 d | 48.8 | 1.26 | 5.131 | 351 | unstable |
| 0.9957739 d | 57.17 | 0.419 | 5.01 | 0 |  (0 transits with data) |
| 1.613448 d | 56.94 | 0.662 | 4.946 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

