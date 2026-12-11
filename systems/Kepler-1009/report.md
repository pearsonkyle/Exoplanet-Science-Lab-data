# Kepler-1009

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164411478 | 7 | 2 min | 119,488 | 2459391 to 2460533 |
| Kepler | kplr007094486 | 17 | 29 min, 59 s | 98,725 | 2454965 to 2456424 |

## Kepler-1009 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | folded (SNR 38.5) | — | 0.03100 +0.00071 −0.00071 | 89.01 +0.15 −0.15 | 0.542 +0.057 −0.068 | 31.32 +1.26 −1.31 | 2.429 +0.050 −0.046 | 961 +44 −43 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455693.45222 ± 0.00201, P 11.3500822 ± 0.0000542 d, 991 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1009 b folded, Kepler](figures/Kepler-1009_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1009 b subtracted; 118,947 points over 1142.48 d, white noise 25290 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.61497 d | 18230 | 1.84 | 8.172 | 3 | candidate (single event: one transit carries 72% of the SNR²) |
| 91.21207 d | 20410 | 2.17 | 7.851 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 72.96966 d | 20410 | 2.17 | 7.851 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 68.40905 d | 20410 | 2.17 | 7.851 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 60.80805 d | 20410 | 2.17 | 7.851 | 2 | candidate (single event: one transit carries 85% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1009 b subtracted; 98,352 points over 1459.46 d, white noise 520 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.9378 d | 240.5 | 2.95 | 6.164 | 36 | candidate |
| 9.702415 d | 248.7 | 0.776 | 6.102 | 4 | alias |
| 9.122246 d | 158.1 | 1.72 | 5.79 | 129 | alias |
| 4.091579 d | 147 | 0.839 | 5.761 | 7 | candidate |
| 6.10387 d | 114.4 | 1.93 | 5.654 | 207 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

