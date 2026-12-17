# Kepler-1880

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121333305 | 5 | 2 min | 88,272 | 2459391 to 2460533 |
| Kepler | kplr005436338 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1880 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 208 | folded (SNR 19.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 224 transits folded at one period: T0 2455711.48361 ± 0.00111, P 6.3091973 ± 0.0000171 d, 544 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1880 b subtracted; 87,890 points over 1142.48 d, white noise 49440 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 5.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.260445 d | 10050 | 0.67 | 6.277 | 57 | candidate |
| 4.318231 d | 12150 | 0.764 | 5.958 | 30 | candidate |
| 29.18233 d | 30800 | 0.984 | 5.889 | 4 | candidate |
| 4.518814 d | 18350 | 0.346 | 5.804 | 28 | candidate |
| 16.16183 d | 27500 | 0.82 | 5.784 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1880 b subtracted; 62,948 points over 1421.2 d, white noise 575.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.96081 d | 412.6 | 1.02 | 6.148 | 5 | candidate |
| 1.540184 d | 166 | 0.294 | 5.839 | 0 |  (0 transits with data) |
| 1.517704 d | 135.5 | 0.373 | 5.382 | 0 |  (0 transits with data) |
| 1.563746 d | 133.2 | 0.393 | 5.334 | 0 |  (0 transits with data) |
| 0.7997538 d | 121.6 | 0.228 | 5.185 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

