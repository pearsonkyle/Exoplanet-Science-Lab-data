# Kepler-1751

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48451491 | 3 | 2 min | 45,862 | 2460340 to 2460559 |
| Kepler | kplr011599038 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1751 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | folded (SNR 11) | — | 0.01393 +0.00066 −0.00064 | 89.08 +0.63 −0.80 | 0.233 +0.182 −0.155 | 14.70 +0.80 −0.76 | 3.542 +0.182 −0.183 | 194 +19 −17 | ok, 149 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 165 transits folded at one period: T0 2455696.71116 ± 0.00326, P 7.0173134 ± 0.0000543 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1751 b folded, Kepler](figures/Kepler-1751_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1751 b subtracted; 45,570 points over 219.425 d, white noise 26460 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.893776 d | 3870 | 0.858 | 5.578 | 68 | candidate |
| 8.509842 d | 6142 | 3.09 | 5.415 | 7 | candidate |
| 12.04271 d | 10510 | 1.46 | 4.784 | 4 | candidate |
| 9.325963 d | 4743 | 4.05 | 4.759 | 7 | candidate |
| 14.91961 d | 8378 | 1.86 | 4.295 | 4 | candidate (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1751 b subtracted; 51,331 points over 1459.45 d, white noise 477 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.279824 d | 132.8 | 3.16 | 6.811 | 117 | candidate |
| 17.42201 d | 157.3 | 3.61 | 6.115 | 60 | candidate |
| 4.639884 d | 92.37 | 2.47 | 5.883 | 232 | alias (odd/even depths differ by 3.2σ) |
| 3.946528 d | 115.2 | 1.02 | 4.997 | 18 | candidate |
| 0.9280327 d | 57.68 | 0.868 | 4.848 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

