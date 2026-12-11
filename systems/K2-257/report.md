# K2-257

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130640162 | 2 | 2 min | 26,531 | 2459553 to 2460799 |
| K2 | ktwo228974324 | 1 | 29 min | 2,380 | 2457583 to 2457652 |

## K2-257 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| K2 | 32 | folded (SNR 9.41) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 43 transits folded at one period: T0 2457617.01098 ± 0.00123, P 1.6055847 ± 0.0000994 d, 303 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-257 b subtracted; 26,393 points over 1245.47 d, white noise 2895 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.382985 d | 1832 | 0.321 | 6.594 | 16 | candidate |
| 4.761756 d | 1929 | 0.56 | 6.533 | 8 | candidate |
| 2.343503 d | 1516 | 0.375 | 6.115 | 17 | candidate |
| 0.5593006 d | 947.1 | 0.234 | 5.976 | 67 | candidate |
| 10.6121 d | 1866 | 0.978 | 5.943 | 4 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-257 b subtracted; 2,310 points over 69.0389 d, white noise 131 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 4.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.07922 d | 2070 | 0.86 | 15 | 0 | threshold (0 transits with data) |
| 17.3232 d | 2743 | 0.793 | 13.27 | 0 |  (0 transits with data) |
| 18.05535 d | 1394 | 0.804 | 12.08 | 0 |  (0 transits with data) |
| 17.53917 d | 1476 | 0.799 | 11.65 | 0 |  (0 transits with data) |
| 14.20903 d | 1047 | 2.31 | 11.25 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 4, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (1680 and 721 ppm): an eclipsing binary at 28.4181 d?) |

![Periodogram, K2](figures/residual_k2.svg)

