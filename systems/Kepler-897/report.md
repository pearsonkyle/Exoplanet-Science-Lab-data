# Kepler-897

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290005350 | 6 | 2 min | 95,783 | 2460313 to 2460584 |
| Kepler | kplr012602568 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-897 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 167 | folded (SNR 27.1) | — | 0.01997 +0.00052 −0.00059 | 87.49 +0.63 −0.49 | 0.546 +0.073 −0.116 | 12.46 +0.77 −0.68 | 4.239 +0.146 −0.076 | 399 +21 −23 | ok, 166 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 180 transits folded at one period: T0 2455694.46258 ± 0.00367, P 8.0472867 ± 0.0000702 d, 361 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-897 b folded, Kepler](figures/Kepler-897_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-897 b subtracted; 95,237 points over 271.474 d, white noise 22280 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 23.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.09961 d | 383100 | 2.66 | 159.5 | 1 | alias (1 transit with data) |
| 64.50133 d | 379200 | 2.72 | 159.5 | 1 | alias (1 transit with data; odd/even depths differ by 44.2σ (379308 and -3029 ppm): an eclipsing binary at 129.0027 d?) |
| 84.76838 d | 377900 | 2.74 | 159.5 | 1 | alias (1 transit with data; odd/even depths differ by 52.5σ (9869 and 377977 ppm): an eclipsing binary at 169.5368 d?) |
| 51.07969 d | 378600 | 2.73 | 159.5 | 1 | alias (1 transit with data) |
| 71.12958 d | 372700 | 2.81 | 159.4 | 1 | threshold (1 transit with data; odd/even depths differ by 63.7σ (372751 and 5958 ppm): an eclipsing binary at 142.2592 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-897 b subtracted; 64,579 points over 1459.45 d, white noise 451.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.619422 d | 196.9 | 0.604 | 5.848 | 0 |  (0 transits with data) |
| 2.186809 d | 89.9 | 0.66 | 5.145 | 0 |  (0 transits with data) |
| 1.70905 d | 69.48 | 0.852 | 5.089 | 0 |  (0 transits with data) |
| 4.096473 d | 77.34 | 1.63 | 5.079 | 321 | candidate |
| 3.418098 d | 94.09 | 0.904 | 4.998 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
