# Kepler-1034

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120762990 | 2 | 2 min | 34,428 | 2460480 to 2460533 |
| Kepler | kplr002693736 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1034 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |
| Kepler | 114 | folded (SNR 33.1) | — | 0.02450 +0.00066 −0.00068 | 89.19 +0.43 −0.32 | 0.373 +0.124 −0.189 | 26.43 +1.47 −1.52 | 3.329 +0.083 −0.068 | 600 +33 −33 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455695.39531 ± 0.0028, P 12.1240270 ± 0.0000806 d, 612 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1034 b folded, Kepler](figures/Kepler-1034_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1034 b subtracted; 34,221 points over 53.2487 d, white noise 27900 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.780176 d | 9922 | 1.49 | 5.461 | 6 | candidate |
| 6.842811 d | 10200 | 1.15 | 5.398 | 7 | candidate |
| 4.473549 d | 9248 | 0.849 | 5.296 | 12 | candidate |
| 1.169382 d | 6525 | 0.445 | 5.267 | 42 | candidate |
| 5.220251 d | 7543 | 1.48 | 5.172 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1034 b subtracted; 64,576 points over 1459.45 d, white noise 442.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.4655 d | 269.5 | 1.18 | 6.141 | 22 | candidate |
| 15.52163 d | 220.4 | 1.05 | 5.888 | 11 | candidate |
| 2.886402 d | 95.16 | 0.94 | 5.629 | 0 |  (0 transits with data) |
| 5.778883 d | 158.2 | 0.639 | 5.487 | 0 |  (0 transits with data) |
| 6.16237 d | 164.1 | 0.602 | 5.313 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

