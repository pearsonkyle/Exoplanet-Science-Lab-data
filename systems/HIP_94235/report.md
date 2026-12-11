# HIP 94235

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 464646604 | 8 | 2 min, 3 min | 116,961 | 2459036 to 2461205 |

## HIP 94235 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 94235 b subtracted; 116,279 points over 2168.21 d, white noise 407.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.68801 d | 7130 | 6.8 | 16.18 | 3 | residue (single event: one transit carries 54% of the SNR²) |
| 83.64458 d | 10010 | 3.47 | 14.91 | 2 | residue (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 13, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (6737 and 12984 ppm): an eclipsing binary at 167.2892 d?) |
| 57.11619 d | 9967 | 4.86 | 14.81 | 4 | residue (single event: one transit carries 74% of the SNR²) |
| 62.50533 d | 8656 | 5.28 | 14.63 | 3 | residue (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 33, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (6685 and 10376 ppm): an eclipsing binary at 125.0107 d?) |
| 86.31688 d | 8652 | 5.28 | 14.63 | 3 | residue (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 24, -3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

