# Kepler-1215

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28230011 | 5 | 2 min | 88,941 | 2460313 to 2460584 |
| Kepler | kplr010813132 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-1215 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 13.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 244 transits folded at one period: T0 2455695.05227 ± 0.00181, P 4.7670357 ± 0.0000205 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1215 b subtracted; 88,477 points over 271.472 d, white noise 16610 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.1974 d | 7944 | 1.54 | 6.704 | 5 | candidate |
| 70.99947 d | 13090 | 1.26 | 6.566 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 15.39872 d | 6554 | 1.26 | 6.125 | 8 | alias |
| 13.59534 d | 5517 | 1.48 | 6.016 | 9 | candidate (one transit deviates (epoch 2, 3.1σ; another planet's transit or a gap's edge?)) |
| 15.15566 d | 6124 | 1.42 | 5.939 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1215 b subtracted; 51,557 points over 1459.45 d, white noise 258.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.90706 d | 268.5 | 1.39 | 5.897 | 10 | alias |
| 48.46374 d | 130.1 | 3.41 | 5.546 | 23 | candidate |
| 13.57382 d | 83.57 | 2.23 | 5.272 | 76 | candidate |
| 21.5297 d | 133.5 | 1.41 | 5.201 | 39 | candidate |
| 4.247933 d | 74.78 | 0.755 | 4.98 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

