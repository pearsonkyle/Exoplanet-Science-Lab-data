# Kepler-1821

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27187386 | 6 | 2 min | 102,032 | 2460313 to 2460584 |
| Kepler | kplr011718144 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1821 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | folded (SNR 20.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455691.17894 ± 0.00154, P 16.4582071 ± 0.0000602 d, 392 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1821 b subtracted; 101,498 points over 271.472 d, white noise 17870 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.81658 d | 14820 | 1.27 | 5.907 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 1.596078 d | 1660 | 1.51 | 5.167 | 89 | candidate |
| 13.05266 d | 4746 | 1.28 | 5.018 | 12 | candidate |
| 4.486309 d | 3592 | 0.804 | 4.999 | 35 | candidate |
| 14.55323 d | 4904 | 2.17 | 4.955 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1821 b subtracted; 64,553 points over 1459.45 d, white noise 282.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.981807 d | 76.57 | 0.588 | 5.435 | 0 |  (0 transits with data) |
| 7.672989 d | 94.46 | 0.952 | 5.34 | 0 |  (0 transits with data) |
| 12.84722 d | 109 | 1.13 | 5.286 | 32 | candidate |
| 1.367517 d | 62.83 | 0.357 | 5.18 | 0 |  (0 transits with data) |
| 0.5816861 d | 37.42 | 0.413 | 5.073 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

