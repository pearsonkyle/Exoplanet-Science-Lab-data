# Kepler-1465

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416279965 | 8 | 2 min | 122,623 | 2460286 to 2460584 |
| Kepler | kplr012735830 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1465 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 16.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455699.63568 ± 0.00129, P 31.8276592 ± 0.0000977 d, 463 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1465 b subtracted; 121,871 points over 298.536 d, white noise 11500 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.22331 d | 5768 | 1.95 | 6.87 | 4 | candidate |
| 0.9122912 d | 2446 | 0.19 | 6.377 | 187 | alias |
| 57.65761 d | 6010 | 1.38 | 6.313 | 4 | candidate (single event: one transit carries 62% of the SNR²) |
| 59.00652 d | 3855 | 4.35 | 6.088 | 3 | candidate |
| 2.208581 d | 2558 | 0.382 | 6.068 | 78 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1465 b subtracted; 64,583 points over 1459.45 d, white noise 290.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.903332 d | 133.3 | 0.469 | 5.961 | 0 |  (0 transits with data) |
| 23.43901 d | 161.9 | 1.2 | 5.879 | 27 | candidate |
| 0.7219842 d | 66.27 | 0.225 | 5.858 | 0 |  (0 transits with data) |
| 13.48305 d | 175.2 | 0.593 | 5.846 | 0 |  (0 transits with data) |
| 21.46772 d | 152.6 | 1.16 | 5.721 | 23 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

