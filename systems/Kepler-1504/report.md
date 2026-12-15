# Kepler-1504

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416281986 | 3 | 2 min | 46,417 | 2460480 to 2460559 |
| Kepler | kplr011860395 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1504 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 4.13) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | not recovered (fold SNR 4.32) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.32; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1504 b subtracted; 46,054 points over 79.3182 d, white noise 34960 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.56686 d | 16340 | 1.29 | 5.584 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 18.90555 d | 12070 | 2.25 | 5.528 | 4 | candidate |
| 16.11332 d | 28010 | 0.818 | 5.441 | 3 | candidate |
| 19.23723 d | 12460 | 3.01 | 5.439 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 6.800747 d | 14320 | 1.04 | 5.423 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1504 b subtracted; 64,458 points over 1459.45 d, white noise 581.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.20877 d | 464.1 | 0.695 | 6.279 | 0 |  (0 transits with data) |
| 29.1438 d | 299.5 | 1.88 | 5.863 | 45 | candidate |
| 8.141287 d | 241.9 | 0.72 | 5.731 | 0 |  (0 transits with data) |
| 31.3601 d | 320.5 | 1.5 | 5.419 | 41 | candidate |
| 9.560898 d | 226 | 0.894 | 5.39 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

