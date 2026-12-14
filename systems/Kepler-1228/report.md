# Kepler-1228

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272596598 | 2 | 2 min | 32,361 | 2460507 to 2460559 |
| Kepler | kplr010024051 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1228 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 79 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 1828 | folded (SNR 63) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1975 transits folded at one period: T0 2455694.06661 ± 0.000974, P 0.5773696 ± 0.00000134 d, 335 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1228 b subtracted; 32,184 points over 52.6541 d, white noise 20540 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.47314 d | 12320 | 1.26 | 5.401 | 3 | candidate |
| 3.116724 d | 7538 | 0.642 | 5.212 | 14 | candidate |
| 2.794034 d | 5955 | 0.875 | 5.135 | 16 | candidate |
| 9.339276 d | 7384 | 1.81 | 5.029 | 5 | candidate |
| 0.697866 d | 3713 | 0.513 | 4.86 | 63 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1228 b subtracted; 51,566 points over 1459.45 d, white noise 297.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.67927 d | 868.4 | 0.335 | 6.818 | 0 |  (0 transits with data) |
| 19.93012 d | 314.4 | 0.369 | 5.771 | 0 |  (0 transits with data) |
| 62.24486 d | 381 | 0.709 | 5.69 | 0 |  (0 transits with data) |
| 58.86035 d | 184.2 | 3.05 | 5.403 | 16 | candidate (single event: one transit carries 56% of the SNR²) |
| 85.57193 d | 308.9 | 1.33 | 4.779 | 5 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

