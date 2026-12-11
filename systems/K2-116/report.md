# K2-116

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 39936432 | 2 | 2 min | 26,072 | 2459448 to 2460829 |
| K2 | ktwo206119924 | 1 | 29 min | 3,100 | 2456977 to 2457046 |

## K2-116 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| K2 | 15 | not recovered (fold SNR 4.59) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.59; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-116 b subtracted; 25,953 points over 1380.83 d, white noise 850.7 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.06396 d | 386.1 | 3.02 | 6.906 | 4 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 2, 3.8σ; another planet's transit or a gap's edge?)) |
| 5.532035 d | 237 | 3.24 | 6.242 | 8 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 4, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (98 and 377 ppm): an eclipsing binary at 11.0641 d?) |
| 6.597279 d | 326.3 | 3.43 | 6.214 | 5 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 3, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (807 and 185 ppm): an eclipsing binary at 13.1946 d?) |
| 10.24625 d | 364.8 | 3 | 6.188 | 4 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 2, 4.0σ; another planet's transit or a gap's edge?)) |
| 2.355853 d | 390.4 | 0.562 | 6.049 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-116 b subtracted; 3,045 points over 69.0797 d, white noise 52.93 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 6.03. Listed: 27.07102 d (639.4 ppm, SNR 20.28, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.07102 d | 639.4 | 4.76 | 20.28 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 27.9432 d | 549.5 | 6.04 | 19.31 | 2 | residue (single event: one transit carries 58% of the SNR²; secondary eclipse at phase 0.914, 59% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |
| 31.70761 d | 600.9 | 4.66 | 19.04 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 32.60152 d | 509.3 | 6.36 | 18.44 | 2 | residue (single event: one transit carries 64% of the SNR²; secondary eclipse at phase 0.072, 68% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 10.56576 d | 322.4 | 4.74 | 17.78 | 6 | threshold (inconsistent depths: χ²/dof 33.5) |

![Periodogram, K2](figures/residual_k2.svg)

