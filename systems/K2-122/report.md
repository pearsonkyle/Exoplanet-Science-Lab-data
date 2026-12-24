# K2-122

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14635562 | 6 | 2 min, 3 min | 78,803 | 2459500 to 2461063 |

## K2-122 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 5.6) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.6; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-122 b subtracted; 78,498 points over 1562.55 d, white noise 2379 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.76. Listed: 66.15321 d (3924 ppm, SNR 10.36, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.64947 d | 3863 | 1.06 | 10.43 | 2 | untested (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 10, 3.8σ; another planet's transit or a gap's edge?)) |
| 66.15321 d | 3924 | 1.15 | 10.36 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 11, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (6337 and 2020 ppm): an eclipsing binary at 132.3064 d?) |
| 60.64044 d | 3924 | 1.15 | 10.36 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, 4.1σ; another planet's transit or a gap's edge?)) |
| 55.97579 d | 3924 | 1.15 | 10.36 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (6337 and 2020 ppm): an eclipsing binary at 111.9516 d?) |
| 51.97752 d | 3924 | 1.15 | 10.36 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 14, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)
