# Kepler-1061

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27776660 | 13 | 30 min, 10 min, 3 min, 2 min | 129,625 | 2458683 to 2460584 |
| Kepler | kplr011923284 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1061 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 110 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 494 | folded (SNR 37.1) | — | 0.01324 +0.00038 −0.00039 | 85.69 +0.67 −0.63 | 0.601 +0.056 −0.071 | 7.98 +0.44 −0.37 | 2.168 +0.054 −0.077 | 175 +10 −10 | ok, 305 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 527 transits folded at one period: T0 2455687.46962 ± 0.0017, P 2.7579763 ± 0.0000111 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1061 b folded, Kepler](figures/Kepler-1061_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1061 b subtracted; 129,009 points over 1900.97 d, white noise 5506 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Listed: 95.59943 d (4397 ppm, SNR 9.191, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.75459 d | 4966 | 9.56 | 10.07 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 95.59943 d | 4397 | 3.78 | 9.191 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 92.22708 d | 4320 | 4.11 | 8.918 | 3 | alias (single event: one transit carries 78% of the SNR²) |
| 94.41268 d | 4015 | 4.88 | 8.833 | 3 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 12, -3.2σ; another planet's transit or a gap's edge?)) |
| 77.32131 d | 3384 | 5.82 | 8.673 | 5 | alias (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1061 b subtracted; 65,017 points over 1470.42 d, white noise 135.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.41448 d | 170.3 | 10.2 | 12.14 | 17 | residue (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 43.9; odd/even depths differ by 10.4σ; odd/even depths differ by 9.1σ (37 and 300 ppm): an eclipsing binary at 166.8290 d?) |
| 96.56651 d | 157.7 | 11.5 | 11.25 | 15 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 10, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.3σ (72 and 250 ppm): an eclipsing binary at 193.1330 d?) |
| 77.21465 d | 142.6 | 10.3 | 10.85 | 19 | residue (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 16.8; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (208 and 84 ppm): an eclipsing binary at 154.4293 d?) |
| 66.72893 d | 122.6 | 12 | 10.85 | 22 | residue (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 34.4) |
| 55.61732 d | 107.4 | 12.3 | 10.3 | 25 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 27.8; odd/even depths differ by 9.4σ; odd/even depths differ by 9.1σ (14 and 207 ppm): an eclipsing binary at 111.2346 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
