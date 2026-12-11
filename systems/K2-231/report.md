# K2-231

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130538732 | 2 | 2 min | 25,105 | 2459770 to 2460828 |
| K2 | ktwo219800881 | 1 | 29 min | 3,167 | 2457302 to 2457383 |

## K2-231 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| K2 | 6 | not recovered (fold SNR 8.99) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 8.99; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-231 b subtracted; 24,971 points over 1058.52 d, white noise 4205 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.83. Listed: 19.41035 d (4377 ppm, SNR 11.17, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.41035 d | 4377 | 3.89 | 11.17 | 3 | candidate (single event: one transit carries 81% of the SNR²) |
| 12.50514 d | 5837 | 4.3 | 10.33 | 1 |  (1 transit with data; odd/even depths differ by 3.8σ (1484 and 5837 ppm): an eclipsing binary at 25.0103 d?) |
| 13.18977 d | 3585 | 2.16 | 10.24 | 3 | unstable (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 1, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (1349 and 4611 ppm): an eclipsing binary at 26.3795 d?) |
| 18.70518 d | 3380 | 2.34 | 10.21 | 3 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 55, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (5590 and 2189 ppm): an eclipsing binary at 37.4104 d?) |
| 17.73782 d | 3632 | 1.69 | 9.647 | 3 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 58, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.0σ (1172 and 5069 ppm): an eclipsing binary at 35.4756 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-231 b subtracted; 2,987 points over 81.2368 d, white noise 181.1 ppm; periods 0.5 to 40.618 d; the periodogram's noise floor is SNR 14.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.08806 d | 12210 | 0.969 | 59.54 | 0 | alias (0 transits with data) |
| 23.1984 d | 11990 | 0.96 | 58.93 | 0 | alias (0 transits with data) |
| 16.31385 d | 13240 | 0.649 | 58.92 | 0 | threshold (0 transits with data) |
| 21.2956 d | 12050 | 1.19 | 57.32 | 0 | alias (0 transits with data) |
| 27.21682 d | 6175 | 4.28 | 51.92 | 1 | threshold (1 transit with data; odd/even depths differ by 29.3σ (348 and 6248 ppm): an eclipsing binary at 54.4336 d?) |

![Periodogram, K2](figures/residual_k2.svg)

