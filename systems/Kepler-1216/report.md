# Kepler-1216

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158486842 | 2 | 2 min | 29,751 | 2460480 to 2460559 |
| Kepler | kplr009395024 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1216 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 309 | folded (SNR 14.6) | — | 0.01221 +0.00050 −0.00049 | 88.26 +1.20 −1.16 | 0.353 +0.187 −0.237 | 11.49 +0.88 −1.01 | 2.714 +0.124 −0.086 | 149 +13 −12 | ok, 299 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 330 transits folded at one period: T0 2455694.77469 ± 0.00238, P 4.3703438 ± 0.0000247 d, 138 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1216 b folded, Kepler](figures/Kepler-1216_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1216 b subtracted; 29,590 points over 79.3179 d, white noise 23070 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.56227 d | 20420 | 1.05 | 5.844 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 19.02391 d | 17450 | 1.35 | 5.69 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 2.096409 d | 8495 | 0.486 | 5.374 | 21 | candidate |
| 1.597007 d | 7985 | 0.401 | 5.093 | 26 | candidate |
| 1.072709 d | 4946 | 0.667 | 4.983 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1216 b subtracted; 64,574 points over 1459.45 d, white noise 349.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.839328 d | 67.85 | 2.69 | 6.119 | 228 | candidate |
| 7.895829 d | 82.99 | 2.37 | 6.117 | 172 | candidate |
| 11.65352 d | 75.68 | 3.46 | 5.623 | 120 | candidate |
| 1.336972 d | 96.12 | 0.239 | 5.433 | 0 |  (0 transits with data) |
| 3.053372 d | 79.9 | 0.786 | 5.417 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

