# Kepler-1246

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298785034 | 7 | 2 min | 117,770 | 2459391 to 2460559 |
| Kepler | kplr011236244 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-1246 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | folded (SNR 12.6) | — | 0.01524 +0.00066 −0.00063 | 89.51 +0.32 −0.34 | 0.240 +0.162 −0.154 | 27.53 +1.13 −1.04 | 3.070 +0.121 −0.154 | 232 +20 −19 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455693.71435 ± 0.00267, P 11.3228374 ± 0.0000717 d, 225 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1246 b folded, Kepler](figures/Kepler-1246_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1246 b subtracted; 117,228 points over 1168.55 d, white noise 18540 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.88926 d | 8574 | 3 | 6.474 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 4.884539 d | 4191 | 0.762 | 6 | 35 | candidate |
| 5.216786 d | 5132 | 0.39 | 5.258 | 34 | candidate |
| 0.8331008 d | 2244 | 0.33 | 5.096 | 198 | candidate |
| 6.067366 d | 2548 | 1.5 | 4.794 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1246 b subtracted; 51,305 points over 1459.45 d, white noise 369.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.035394 d | 141.3 | 0.704 | 5.871 | 0 |  (0 transits with data) |
| 14.40129 d | 201.3 | 1 | 5.809 | 4 | candidate |
| 2.282508 d | 106 | 0.54 | 5.693 | 0 |  (0 transits with data) |
| 7.83902 d | 141.8 | 1 | 5.681 | 4 | candidate |
| 1.141259 d | 92.4 | 0.337 | 5.536 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

