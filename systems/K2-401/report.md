# K2-401

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 345063080 | 6 | 30 min, 10 min, 2 min, 3 min | 52,720 | 2458518 to 2461063 |
| K2 | ktwo248527514 | 1 | 29 min | 3,344 | 2457906 to 2457985 |

## K2-401 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 4.73) | — | — | — | — | — | — | — | not run |
| K2 | 13 | folded (SNR 7.94) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.73; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 13 transits folded at one period: T0 2457944.74633 ± 0.00171, P 6.2894489 ± 0.000472 d, 905 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-401 b subtracted; 52,495 points over 2544.97 d, white noise 6233 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 8.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.94023 d | 4848 | 4.71 | 8.838 | 2 | untested (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 11, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 7.9σ (12699 and 2452 ppm): an eclipsing binary at 133.8805 d?) |
| 55.78353 d | 4848 | 4.71 | 8.838 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 6.9σ; another planet's transit or a gap's edge?)) |
| 71.00421 d | 4202 | 4.71 | 8.609 | 3 | untested (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 10, 7.6σ; another planet's transit or a gap's edge?)) |
| 35.08464 d | 4600 | 4.68 | 8.238 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 21, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 8.1σ (12754 and 2097 ppm): an eclipsing binary at 70.1693 d?) |
| 61.70057 d | 4578 | 4.68 | 8.199 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 12, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 8.1σ (2097 and 12759 ppm): an eclipsing binary at 123.4011 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-401 b subtracted; 3,217 points over 78.9077 d, white noise 312.8 ppm; periods 0.5 to 39.454 d; the periodogram's noise floor is SNR 10.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.48964 d | 16750 | 4.31 | 55.98 | 1 | alias (1 transit with data) |
| 23.64484 d | 18190 | 1.71 | 53.75 | 1 | alias (1 transit with data) |
| 22.85876 d | 17790 | 1.82 | 53.18 | 1 | alias (1 transit with data) |
| 25.33676 d | 17650 | 3.25 | 53.03 | 1 | alias (1 transit with data) |
| 19.65999 d | 19060 | 1.15 | 50.87 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

