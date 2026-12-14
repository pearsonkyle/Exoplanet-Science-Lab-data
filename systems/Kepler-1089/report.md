# Kepler-1089

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350810654 | 9 | 10 min, 3 min, 2 min | 84,433 | 2459391 to 2460559 |
| Kepler | kplr011348997 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1089 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 217 | folded (SNR 35.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 239 transits folded at one period: T0 2455806.88662 ± 0.00125, P 5.1324810 ± 0.0000179 d, 742 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1089 b subtracted; 84,046 points over 1168.56 d, white noise 28090 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.8019 d | 41670 | 2.81 | 6.782 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 46.40908 d | 44070 | 1.01 | 6.72 | 5 | candidate |
| 81.3074 d | 54480 | 1.02 | 6.573 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 84.57657 d | 27400 | 4.68 | 6.428 | 3 | candidate |
| 72.23185 d | 54060 | 1.43 | 6.369 | 2 | candidate (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1089 b subtracted; 54,778 points over 1238.54 d, white noise 456.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.86017 d | 522.4 | 1.02 | 6.882 | 2 | candidate |
| 0.8062907 d | 123.9 | 0.238 | 6.163 | 0 |  (0 transits with data) |
| 3.26329 d | 119.7 | 0.968 | 5.987 | 0 |  (0 transits with data) |
| 2.206378 d | 143.4 | 0.425 | 5.699 | 0 |  (0 transits with data) |
| 4.564773 d | 203.8 | 0.423 | 5.693 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

