# K2-358

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197241396 | 4 | 10 min, 2 min | 24,795 | 2459500 to 2460286 |
| K2 | ktwo211914998 | 1 | 29 min | 2,162 | 2458252 to 2458302 |

## K2-358 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| K2 | 3 | not recovered (fold SNR 6.8) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.8; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-358 b subtracted; 24,688 points over 785.369 d, white noise 5333 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 13.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.70886 d | 179100 | 0.217 | 86.51 | 1 | threshold (1 transit with data) |
| 7.16144 d | 126900 | 0.164 | 73.53 | 2 | threshold |
| 18.40857 d | 118400 | 0.224 | 65.17 | 2 | threshold (odd/even depths differ by 65.0σ (8651 and 249198 ppm): an eclipsing binary at 36.8171 d?) |
| 6.265872 d | 75510 | 0.157 | 55.02 | 4 | threshold (odd/even depths differ by 56.2σ (146587 and -1006 ppm): an eclipsing binary at 12.5317 d?) |
| 50.1635 d | 79160 | 1.22 | 55.01 | 2 | threshold (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, 8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.8σ; odd/even depths differ by 13.2σ (76037 and 115812 ppm): an eclipsing binary at 100.3270 d?; odd/even transits offset by -57.9 min (195.8σ): an eccentric eclipsing binary at 100.3270 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-358 b subtracted; 2,102 points over 50.4259 d, white noise 219.6 ppm; periods 0.5 to 25.213 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.58541 d | 4772 | 1.41 | 14.63 | 1 | threshold (1 transit with data) |
| 12.21025 d | 2195 | 2.73 | 12.26 | 4 | unstable (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 24.8) |
| 18.31667 d | 2369 | 2.42 | 11.83 | 3 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 1, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.4σ (35 and 3620 ppm): an eclipsing binary at 36.6333 d?) |
| 20.86346 d | 4384 | 1.93 | 11.8 | 1 |  (1 transit with data; odd/even depths differ by 7.7σ (-98 and 4380 ppm): an eclipsing binary at 41.7269 d?) |
| 11.28955 d | 3766 | 1.12 | 11.7 | 1 | residue (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

