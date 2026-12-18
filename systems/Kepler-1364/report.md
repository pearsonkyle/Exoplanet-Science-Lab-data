# Kepler-1364

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27396284 | 13 | 30 min, 10 min, 3 min, 2 min | 129,824 | 2458683 to 2460584 |
| Kepler | kplr011565924 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Kepler-1364 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 4.41) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 11.9) | — | 0.01043 +0.00057 −0.00052 | 88.29 +1.20 −1.45 | 0.451 +0.236 −0.305 | 15.06 +1.60 −2.77 | 6.108 +0.258 −0.261 | 109 +12 −11 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455695.11699 ± 0.00482, P 13.3218371 ± 0.000151 d, 101 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1364 b folded, Kepler](figures/Kepler-1364_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1364 b subtracted; 129,142 points over 1900.97 d, white noise 4398 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.0201 d | 5056 | 2.91 | 7.124 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 96.04699 d | 2568 | 5.7 | 6.248 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 76.62234 d | 1506 | 5.7 | 5.848 | 5 | alias (single event: one transit carries 50% of the SNR²) |
| 70.41073 d | 1217 | 8.01 | 5.698 | 6 | candidate |
| 57.46801 d | 1021 | 8.01 | 5.202 | 6 | alias (single event: one transit carries 53% of the SNR²; odd/even depths differ by 3.6σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1364 b subtracted; 65,042 points over 1470.42 d, white noise 120.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.170094 d | 14.77 | 10.7 | 5.53 | 634 | candidate |
| 10.4861 d | 59.34 | 1.44 | 5.23 | 115 | candidate |
| 4.76743 d | 27.13 | 4.87 | 5.041 | 282 | candidate |
| 1.085082 d | 9.802 | 9.72 | 4.938 | 1257 | alias |
| 6.359371 d | 26.64 | 6.73 | 4.818 | 218 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

