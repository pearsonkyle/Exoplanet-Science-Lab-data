# Kepler-1045

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164670756 | 2 | 2 min | 30,292 | 2460480 to 2460559 |
| Kepler | kplr008802693 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1045 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 27.8) | — | 0.03106 +0.00084 −0.00085 | 88.98 +0.12 −0.11 | 0.773 +0.035 −0.042 | 43.60 +2.98 −2.64 | 3.156 +0.097 −0.080 | 965 +53 −52 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455695.47903 ± 0.0026, P 26.4104079 ± 0.000163 d, 792 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1045 b folded, Kepler](figures/Kepler-1045_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1045 b subtracted; 30,114 points over 79.3176 d, white noise 33610 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.662759 d | 33720 | 0.321 | 5.873 | 4 | candidate |
| 14.29458 d | 12500 | 1.9 | 5.311 | 4 | candidate |
| 8.215908 d | 8895 | 1.92 | 5.055 | 7 | candidate |
| 1.337138 d | 6734 | 0.755 | 4.904 | 30 | candidate |
| 1.559235 d | 11070 | 0.293 | 4.899 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1045 b subtracted; 64,581 points over 1459.45 d, white noise 441.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.53438 d | 115 | 0.375 | 5.858 | 0 |  (0 transits with data) |
| 19.50386 d | 222.8 | 1.24 | 5.762 | 38 | candidate |
| 4.144241 d | 126.3 | 0.807 | 5.728 | 0 |  (0 transits with data) |
| 2.603061 d | 79.85 | 1.27 | 5.715 | 291 | candidate |
| 15.08303 d | 180.3 | 1.4 | 5.701 | 75 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

