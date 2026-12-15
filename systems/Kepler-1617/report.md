# Kepler-1617

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158625761 | 11 | 30 min, 10 min, 2 min | 83,900 | 2458683 to 2460559 |
| Kepler | kplr009701962 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1617 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.25) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 8.35) | — | 0.00755 +0.00041 −0.00043 | 89.62 +0.27 −0.36 | 0.190 +0.172 −0.133 | 28.58 +1.20 −1.07 | 7.193 +0.295 −0.361 | 57 +6 −6 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455696.06682 ± 0.00864, P 27.4785890 ± 0.000563 d, 55.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1617 b folded, Kepler](figures/Kepler-1617_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1617 b subtracted; 83,423 points over 1875.84 d, white noise 6230 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.30844 d | 5143 | 5.4 | 9.789 | 5 | candidate (single event: one transit carries 54% of the SNR²) |
| 78.09003 d | 7675 | 3.78 | 9.062 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 96.97996 d | 6383 | 5.4 | 9.048 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 91.14554 d | 6787 | 4.87 | 8.864 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 95.06993 d | 5850 | 4.97 | 8.677 | 3 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1617 b subtracted; 64,571 points over 1459.45 d, white noise 152.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.03127 d | 47.2 | 2.91 | 6.251 | 87 | candidate |
| 41.99049 d | 98.46 | 1.81 | 6.217 | 32 | candidate |
| 9.675343 d | 56.03 | 1.04 | 5.589 | 9 | alias |
| 9.949325 d | 51.99 | 1.24 | 5.574 | 67 | candidate |
| 2.162878 d | 19.16 | 1.83 | 5.36 | 617 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

