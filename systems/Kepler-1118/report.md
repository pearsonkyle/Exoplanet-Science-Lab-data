# Kepler-1118

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239238425 | 2 | 2 min | 34,606 | 2460507 to 2460559 |
| Kepler | kplr008260902 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1118 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | folded (SNR 17.8) | — | 0.02088 +0.00104 −0.00088 | 89.48 +0.34 −0.33 | 0.466 +0.191 −0.291 | 51.17 +5.15 −7.16 | 5.238 +0.186 −0.153 | 436 +45 −36 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455686.70578 ± 0.00446, P 38.6715858 ± 0.000409 d, 419 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1118 b folded, Kepler](figures/Kepler-1118_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1118 b subtracted; 34,428 points over 52.6542 d, white noise 31430 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.24279 d | 13590 | 1.85 | 5.526 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 20.01202 d | 9117 | 5.72 | 5.512 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 19.53179 d | 13320 | 1.68 | 5.114 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 0.9317551 d | 2864 | 1.91 | 5.011 | 51 | candidate |
| 1.554131 d | 3557 | 1.93 | 4.817 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1118 b subtracted; 64,569 points over 1459.45 d, white noise 386.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.86019 d | 254.2 | 0.938 | 5.891 | 0 |  (0 transits with data) |
| 22.33088 d | 183.8 | 1.37 | 5.408 | 44 | candidate |
| 1.069231 d | 79.36 | 0.348 | 5.332 | 0 |  (0 transits with data) |
| 3.670994 d | 105.3 | 0.635 | 5.212 | 0 |  (0 transits with data) |
| 5.486366 d | 109.7 | 0.856 | 5.163 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

