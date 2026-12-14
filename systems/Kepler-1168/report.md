# Kepler-1168

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158412890 | 3 | 2 min | 45,244 | 2460480 to 2460559 |
| Kepler | kplr010329469 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1168 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.52) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 16.7) | — | 0.02425 +0.00083 −0.00082 | 89.61 +0.11 −0.08 | 0.491 +0.081 −0.122 | 72.47 +3.99 −3.62 | 5.300 +0.132 −0.145 | 588 +41 −39 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 26 transits folded at one period: T0 2455671.90579 ± 0.00464, P 55.8220872 ± 0.000615 d, 569 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1168 b folded, Kepler](figures/Kepler-1168_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1168 b subtracted; 44,991 points over 79.3179 d, white noise 32740 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.037614 d | 11190 | 0.458 | 6.211 | 30 | candidate |
| 38.73522 d | 25520 | 1.14 | 6.007 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 34.49249 d | 18980 | 2 | 5.952 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 16.9798 d | 13300 | 1.87 | 5.778 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 24.87469 d | 16920 | 1.79 | 5.7 | 3 | alias (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1168 b subtracted; 64,606 points over 1459.45 d, white noise 457.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.848358 d | 101.8 | 0.565 | 5.65 | 0 |  (0 transits with data) |
| 34.78626 d | 256.8 | 1.63 | 5.625 | 38 | candidate |
| 14.27681 d | 205.6 | 0.946 | 5.405 | 0 |  (0 transits with data) |
| 10.82774 d | 117.4 | 2.21 | 5.308 | 121 | candidate |
| 12.03664 d | 154.1 | 1.41 | 5.297 | 94 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

