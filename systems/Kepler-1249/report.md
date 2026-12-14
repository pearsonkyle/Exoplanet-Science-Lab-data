# Kepler-1249

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272719153 | 2 | 2 min | 35,879 | 2460507 to 2460559 |
| Kepler | kplr008380709 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1249 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 12.3) | — | 0.01544 +0.00072 −0.00072 | 89.18 +0.57 −0.73 | 0.387 +0.238 −0.262 | 26.69 +2.28 −3.90 | 6.497 +0.258 −0.245 | 238 +23 −22 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455686.12566 ± 0.00547, P 24.3345205 ± 0.000316 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1249 b folded, Kepler](figures/Kepler-1249_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1249 b subtracted; 35,703 points over 52.6541 d, white noise 49860 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.15779 d | 21880 | 1.8 | 5.689 | 5 | candidate (single event: one transit carries 53% of the SNR²) |
| 0.5086755 d | 3246 | 5.22 | 5.544 | 101 | alias |
| 1.017334 d | 5701 | 2.69 | 5.331 | 49 | candidate |
| 5.09455 d | 12660 | 2.44 | 5.265 | 10 | candidate |
| 16.02412 d | 27160 | 4.01 | 5.202 | 3 | candidate (single event: one transit carries 87% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1249 b subtracted; 64,581 points over 1459.45 d, white noise 405.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.5809 d | 186.7 | 2.31 | 5.704 | 40 | candidate |
| 5.780021 d | 149.4 | 0.585 | 5.501 | 0 |  (0 transits with data) |
| 4.660171 d | 88.25 | 1.33 | 5.386 | 190 | candidate |
| 11.11824 d | 98.69 | 2.26 | 5.05 | 116 | alias |
| 7.148812 d | 103.2 | 1.25 | 4.935 | 94 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

