# Kepler-1222

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27240404 | 6 | 2 min | 101,720 | 2460313 to 2460584 |
| Kepler | kplr011461433 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1222 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 74 | not recovered (fold SNR 3.01) | — | — | — | — | — | — | — | not run |
| Kepler | 692 | folded (SNR 16.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 748 transits folded at one period: T0 2455693.90582 ± 0.00117, P 1.9169446 ± 0.00000533 d, 87.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1222 b subtracted; 101,192 points over 271.472 d, white noise 9700 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.77453 d | 8015 | 0.416 | 5.771 | 5 | candidate (single event: one transit carries 51% of the SNR²) |
| 14.14533 d | 2284 | 2.4 | 5.747 | 11 | candidate |
| 2.999736 d | 1499 | 1.11 | 5.331 | 47 | candidate |
| 9.720162 d | 3033 | 0.901 | 5.148 | 13 | candidate |
| 0.5185265 d | 1153 | 0.289 | 5.012 | 270 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1222 b subtracted; 64,571 points over 1459.45 d, white noise 202 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.45801 d | 146 | 2.91 | 6.466 | 17 | candidate |
| 5.763285 d | 81.04 | 0.638 | 5.983 | 0 |  (0 transits with data) |
| 5.439639 d | 31.1 | 3.33 | 5.533 | 244 | candidate |
| 0.7046299 d | 24.06 | 0.69 | 5.319 | 0 |  (0 transits with data) |
| 1.409264 d | 30.49 | 0.742 | 4.947 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

