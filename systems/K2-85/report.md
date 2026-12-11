# K2-85

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14160842 | 5 | 2 min | 75,223 | 2459448 to 2460259 |
| K2 | ktwo210707130 | 1 | 29 min | 3,266 | 2457062 to 2457133 |

## K2-85 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 156 | folded (SNR 8.31) | — | 0.01838 +0.00229 −0.00231 | 79.81 +4.35 −2.98 | 0.766 +0.100 −0.279 | 4.23 +0.74 −0.58 | 0.828 +0.208 −0.117 | 338 +89 −80 | ok, 155 windows |
| K2 | 47 | folded (SNR 42.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; all 178 transits folded at one period: T0 2459853.49769 ± 0.000948, P 0.6845455 ± 0.00000277 d, 351 ppm in the fold.

K2: too shallow to time transit by transit; all 103 transits folded at one period: T0 2457097.54095 ± 0.00071, P 0.6844894 ± 0.0000238 d, 341 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-85 b folded, TESS](figures/K2-85_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-85 b subtracted; 74,950 points over 811.686 d, white noise 2113 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.77819 d | 2165 | 5.06 | 13.37 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 57.35078 d | 2163 | 5.06 | 13.37 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 62.13001 d | 2155 | 5.11 | 13.36 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 33.27076 d | 1396 | 4.36 | 11.44 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 32.92209 d | 1522 | 4.65 | 10.44 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, -2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (2001 and 1027 ppm): an eclipsing binary at 65.8442 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-85 b subtracted; 3,252 points over 70.6326 d, white noise 70.27 ppm; periods 0.5 to 35.316 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5108281 d | 61770 | 0.271 | 19.17 | 0 | alias (0 transits with data) |
| 0.5924401 d | 2248 | 0.109 | 18.01 | 0 | alias (0 transits with data) |
| 25.21762 d | 353.1 | 5.4 | 17.38 | 3 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 9.3σ (87 and 489 ppm): an eclipsing binary at 50.4352 d?) |
| 0.8377589 d | 40960 | 0.241 | 17.29 | 0 | alias (0 transits with data) |
| 0.878618 d | 97890 | 0.292 | 17.21 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

