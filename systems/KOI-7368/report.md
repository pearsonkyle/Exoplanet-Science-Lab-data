# KOI-7368

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27010191 | 10 | 30 min, 2 min | 144,006 | 2458683 to 2460559 |
| Kepler | kplr010736489 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## KOI-7368 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 1.47) | — | — | — | — | — | — | — | not run |
| Kepler | 199 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-7368 b subtracted; 143,397 points over 1875.84 d, white noise 3964 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.33901 d | 15390 | 5.7 | 8.281 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 9, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.1σ (24882 and 9074 ppm): an eclipsing binary at 144.6780 d?) |
| 93.77094 d | 16360 | 4.82 | 8.174 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 11, -3.1σ; another planet's transit or a gap's edge?)) |
| 87.71418 d | 15650 | 5.71 | 8.159 | 3 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 8, 2.9σ; another planet's transit or a gap's edge?)) |
| 1.290201 d | 1163 | 11 | 7.802 | 199 | candidate |
| 2.562605 d | 1624 | 10.3 | 7.542 | 99 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-7368 b subtracted; 64,699 points over 1470.4 d, white noise 360 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.625013 d | 992 | 14.6 | 14.92 | 523 | threshold (inconsistent depths: χ²/dof 1.8) |
| 2.568783 d | 879.9 | 15.8 | 14.06 | 541 | threshold (inconsistent depths: χ²/dof 1.9) |
| 20.53557 d | 3000 | 6.23 | 11.43 | 62 | residue (inconsistent depths: χ²/dof 7.3; secondary eclipse at phase 0.318, 61% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 5.249901 d | 1120 | 13.2 | 11.37 | 261 | alias (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.505, 86% of the transit's depth (SNR 9.6): a companion that bright is a star (eclipsing binary)) |
| 1.31127 d | 542.4 | 12.6 | 10.8 | 1047 | alias (inconsistent depths: χ²/dof 1.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

