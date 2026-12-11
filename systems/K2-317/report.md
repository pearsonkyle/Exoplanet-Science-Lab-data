# K2-317

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 70412892 | 1 | 2 min | 12,513 | 2460775 to 2460800 |
| K2 | ktwo249557502 | 1 | 29 min | 3,703 | 2457990 to 2458077 |

## K2-317 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| K2 | 11 | folded (SNR 13.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 14 transits folded at one period: T0 2458031.46093 ± 0.001, P 6.2242933 ± 0.000247 d, 6130 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-317 b subtracted; 12,441 points over 24.23 d, white noise 53030 ppm; periods 0.5 to 11.639 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.700824 d | 47690 | 0.171 | 6.243 | 12 | alias |
| 0.8504575 d | 36080 | 0.157 | 6.12 | 22 | alias |
| 1.903138 d | 52850 | 0.203 | 5.72 | 7 | candidate |
| 0.6343095 d | 29310 | 0.17 | 5.678 | 27 | candidate |
| 6.742666 d | 45990 | 0.587 | 5.517 | 3 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-317 b subtracted; 3,588 points over 87.3051 d, white noise 1765 ppm; periods 0.5 to 43.653 d; the periodogram's noise floor is SNR 4.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.10469 d | 10860 | 6.3 | 23.76 | 2 | residue (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 1, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.6σ (7791 and 13913 ppm): an eclipsing binary at 62.2094 d?) |
| 35.36239 d | 12200 | 4.33 | 22.25 | 3 | residue (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 2, -6.7σ; another planet's transit or a gap's edge?)) |
| 17.68509 d | 7653 | 4.4 | 17.81 | 5 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 56.2; odd/even depths differ by 13.2σ; odd/even depths differ by 13.3σ (565 and 12274 ppm): an eclipsing binary at 35.3702 d?) |
| 25.96976 d | 8565 | 4.6 | 17.33 | 3 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 94.1; odd/even depths differ by 13.0σ; odd/even depths differ by 11.9σ (924 and 13230 ppm): an eclipsing binary at 51.9395 d?; secondary eclipse at phase 0.963, 80% of the transit's depth (SNR 12.8): a companion that bright is a star (eclipsing binary)) |
| 24.97283 d | 11330 | 2.96 | 16.7 | 3 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 46.9) |

![Periodogram, K2](figures/residual_k2.svg)

