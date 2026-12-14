# Kepler-1111

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271663670 | 2 | 2 min | 34,535 | 2460507 to 2460559 |
| Kepler | kplr009351920 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1111 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 152 | folded (SNR 23.6) | — | 0.01587 +0.00086 −0.00067 | 88.27 +1.18 −1.29 | 0.512 +0.215 −0.323 | 17.03 +2.40 −3.22 | 3.452 +0.099 −0.090 | 252 +28 −21 | ok, 149 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 165 transits folded at one period: T0 2455689.96198 ± 0.00288, P 8.7961823 ± 0.0000601 d, 237 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1111 b folded, Kepler](figures/Kepler-1111_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1111 b subtracted; 34,345 points over 52.654 d, white noise 18440 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.377871 d | 6561 | 0.264 | 5.045 | 35 | candidate |
| 1.929846 d | 6670 | 0.346 | 4.957 | 25 | alias |
| 6.269165 d | 7966 | 0.793 | 4.907 | 8 | candidate |
| 1.779094 d | 4141 | 0.792 | 4.828 | 27 | candidate |
| 0.9649179 d | 4422 | 0.352 | 4.642 | 49 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1111 b subtracted; 64,567 points over 1459.45 d, white noise 280.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.406668 d | 49.8 | 0.699 | 5.743 | 0 |  (0 transits with data) |
| 1.775469 d | 61.52 | 0.567 | 5.65 | 0 |  (0 transits with data) |
| 4.837711 d | 81.95 | 0.856 | 5.602 | 0 |  (0 transits with data) |
| 5.849407 d | 59.04 | 1.82 | 5.388 | 224 | alias |
| 6.904208 d | 92.34 | 0.888 | 5.383 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

