# KOI-142

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122712595 | 9 | 30 min, 2 min | 148,708 | 2458683 to 2460559 |
| Kepler | kplr005446285 | 44 | 29 min, 59 s | 1,666,476 | 2454954 to 2456424 |

## KOI-142 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 115 | part by part | — | 0.03337 +0.00032 −0.00034 | 89.15 +0.15 −0.15 | 0.343 +0.053 −0.057 | 23.07 +0.43 −0.46 | 3.536 +0.016 −0.017 | 1114 +21 −23 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; each part searched for its local period and phase: T0 2454976.59628 ± null, P 10.9530219 ± 0.00158 d, 15.8 ppm in the fold.

Kepler fit: 58 of 116 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![KOI-142 b folded, Kepler](figures/KOI-142_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-142 b subtracted; 148,126 points over 1875.84 d, white noise 5657 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.58675 d | 16630 | 3.12 | 9.988 | 1 |  (1 transit with data; odd/even depths differ by 6.2σ (4532 and 16819 ppm): an eclipsing binary at 191.1735 d?; odd/even transits offset by 80.5 min (6.9σ): an eccentric eclipsing binary at 191.1735 d?) |
| 75.10588 d | 4978 | 3.36 | 8.36 | 2 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?)) |
| 88.67837 d | 7529 | 1.46 | 6.983 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?)) |
| 76.12753 d | 4394 | 2.87 | 6.887 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 7.4σ; another planet's transit or a gap's edge?)) |
| 96.6753 d | 4670 | 1.22 | 5.711 | 3 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (2718 and 21780 ppm): an eclipsing binary at 193.3506 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-142 b subtracted; 1,651,927 points over 1455.08 d, white noise 545.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.04846 d | 158 | 3.89 | 13.79 | 16 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 59.7) |
| 76.76179 d | 160.4 | 3.48 | 13.36 | 17 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 62.1) |
| 66.00105 d | 154.3 | 3.35 | 13.23 | 18 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 67.4) |
| 57.57273 d | 116.2 | 3.43 | 11.48 | 24 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 46.9; odd/even depths differ by 8.0σ; odd/even depths differ by 8.2σ (27 and 194 ppm): an eclipsing binary at 115.1455 d?) |
| 42.02522 d | 93.49 | 3.79 | 11.19 | 31 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 30.3; odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (28 and 157 ppm): an eclipsing binary at 84.0504 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

