# K2-71

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 402287746 | 3 | 2 min | 39,083 | 2459448 to 2460829 |
| K2 | ktwo206192813 | 1 | 29 min | 3,009 | 2456977 to 2457046 |

## K2-71 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 7.51) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 10 transits folded at one period: T0 2457008.33473 ± 0.00168, P 6.9850376 ± 0.000589 d, 2070 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-71 b subtracted; 38,890 points over 1380.82 d, white noise 14550 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.617504 d | 5747 | 0.588 | 6.694 | 21 | candidate |
| 8.10204 d | 4978 | 2.16 | 5.834 | 6 | candidate |
| 3.183293 d | 5746 | 0.527 | 5.786 | 18 | candidate |
| 0.7513347 d | 3636 | 0.301 | 5.541 | 72 | candidate |
| 4.852867 d | 6196 | 0.659 | 5.519 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-71 b subtracted; 2,924 points over 68.8756 d, white noise 666.7 ppm; periods 0.5 to 34.438 d; the periodogram's noise floor is SNR 3.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.48141 d | 3848 | 0.818 | 8.034 | 0 |  (0 transits with data) |
| 24.64205 d | 2110 | 4.02 | 7.935 | 3 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 1, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (898 and 2904 ppm): an eclipsing binary at 49.2841 d?) |
| 9.383386 d | 2715 | 0.756 | 7.482 | 0 |  (0 transits with data) |
| 10.61443 d | 15200 | 0.381 | 7.311 | 0 |  (0 transits with data) |
| 6.827823 d | 1836 | 0.874 | 6.743 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

