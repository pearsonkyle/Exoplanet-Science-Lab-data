# K2-147

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 398275886 | 3 | 30 min, 2 min | 33,525 | 2458657 to 2460828 |
| K2 | ktwo213715787 | 1 | 29 min | 3,172 | 2457302 to 2457383 |

## K2-147 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 68 | not recovered (fold SNR 6.01) | — | — | — | — | — | — | — | not run |
| K2 | 49 | folded (SNR 15.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.01; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 85 transits folded at one period: T0 2457342.34736 ± 0.000711, P 0.9619877 ± 0.0000292 d, 483 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-147 b subtracted; 33,386 points over 2171.24 d, white noise 3577 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.82. Listed: 30.40152 d (4887 ppm, SNR 11.33, 2 transits); 39.52222 d (4887 ppm, SNR 11.33, 2 transits); 32.93498 d (4874 ppm, SNR 11.32, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.40152 d | 4887 | 2.62 | 11.33 | 2 | candidate (single event: one transit carries 90% of the SNR²) |
| 39.52222 d | 4887 | 2.62 | 11.33 | 2 | candidate (single event: one transit carries 90% of the SNR²) |
| 32.93498 d | 4874 | 2.62 | 11.32 | 2 | candidate (single event: one transit carries 90% of the SNR²) |
| 23.74539 d | 4624 | 2.03 | 10.51 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?)) |
| 34.53932 d | 4560 | 2.03 | 10.43 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (6354 and 2269 ppm): an eclipsing binary at 69.0786 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-147 b subtracted; 3,000 points over 81.0325 d, white noise 225.4 ppm; periods 0.5 to 39.412 d; the periodogram's noise floor is SNR 5.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.12107 d | 2876 | 2.83 | 18.78 | 1 | threshold (1 transit with data) |
| 20.35775 d | 3038 | 2.31 | 18.4 | 1 | alias (1 transit with data) |
| 21.29659 d | 3000 | 2.56 | 18.32 | 1 |  (1 transit with data; odd/even depths differ by 11.7σ (-456 and 2984 ppm): an eclipsing binary at 42.5932 d?) |
| 23.22712 d | 3290 | 2.14 | 18.22 | 1 |  (1 transit with data) |
| 20.92531 d | 3624 | 1.62 | 17.94 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
