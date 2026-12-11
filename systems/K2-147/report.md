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

**TESS:** K2-147 b subtracted; 33,383 points over 2171.24 d, white noise 3588 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.71. Listed: 39.52188 d (4956 ppm, SNR 11.21, 2 transits); 32.93433 d (5181 ppm, SNR 11.14, 2 transits); 23.74539 d (4611 ppm, SNR 10.16, 2 transits); 37.99326 d (4580 ppm, SNR 10.15, 2 transits); 27.13804 d (4578 ppm, SNR 10.15, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.52188 d | 4956 | 2.62 | 11.21 | 2 | candidate (single event: one transit carries 90% of the SNR²) |
| 32.93433 d | 5181 | 2.41 | 11.14 | 2 | candidate (single event: one transit carries 90% of the SNR²) |
| 30.40127 d | 5160 | 2.41 | 11.14 | 1 |  (1 transit with data) |
| 23.74539 d | 4611 | 2.03 | 10.16 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?)) |
| 34.53932 d | 4582 | 2.03 | 10.15 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (6424 and 2271 ppm): an eclipsing binary at 69.0786 d?) |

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

