# Kepler-1783

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 168811794 | 8 | 30 min, 10 min, 2 min | 83,832 | 2458683 to 2460559 |
| Kepler | kplr006061773 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1783 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 1.41) | — | — | — | — | — | — | — | not run |
| Kepler | 168 | folded (SNR 12.3) | — | 0.01225 +0.00079 −0.00072 | 88.67 +0.62 −0.42 | 0.494 +0.120 −0.223 | 21.13 +1.25 −1.37 | 2.654 +0.196 −0.178 | 150 +20 −17 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 177 transits folded at one period: T0 2455691.38841 ± 0.0017, P 8.2773759 ± 0.0000396 d, 182 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1783 b folded, Kepler](figures/Kepler-1783_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1783 b subtracted; 83,444 points over 1875.84 d, white noise 3782 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.71486 d | 69790 | 1.18 | 29.73 | 1 | threshold (1 transit with data) |
| 61.8099 d | 69790 | 1.18 | 29.73 | 1 | alias (1 transit with data) |
| 93.83644 d | 56570 | 1.74 | 29.38 | 1 | threshold (1 transit with data) |
| 98.63191 d | 17400 | 4.97 | 20.21 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.8σ; odd/even depths differ by 18.9σ (5820 and 40083 ppm): an eclipsing binary at 197.2638 d?) |
| 89.28875 d | 18410 | 4.55 | 20.08 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 16.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1783 b subtracted; 64,970 points over 1470.42 d, white noise 119.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.57512 d | 230 | 16.9 | 19.18 | 87 | residue (inconsistent depths: χ²/dof 16.7; odd/even transits offset by -153.3 min (4.6σ): an eccentric eclipsing binary at 33.1502 d?; secondary eclipse at phase 0.460, 66% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 66.30333 d | 414.4 | 16.1 | 16.92 | 21 | residue (inconsistent depths: χ²/dof 41.4; secondary eclipse at phase 0.752, 60% of the transit's depth (SNR 10.3): a companion that bright is a star (eclipsing binary)) |
| 33.14565 d | 282.3 | 15.7 | 15.94 | 42 | residue (inconsistent depths: χ²/dof 26.9; odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (151 and 410 ppm): an eclipsing binary at 66.2913 d?; secondary eclipse at phase 0.502, 70% of the transit's depth (SNR 11.3): a companion that bright is a star (eclipsing binary)) |
| 49.72547 d | 309.8 | 19.5 | 15.89 | 28 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 23.1; odd/even depths differ by 3.3σ; odd/even depths differ by 3.5σ (388 and 251 ppm): an eclipsing binary at 99.4509 d?; odd/even transits offset by -194.3 min (3.3σ): an eccentric eclipsing binary at 99.4509 d?; secondary eclipse at phase 0.666, 60% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 99.45128 d | 416.9 | 16.9 | 13.98 | 13 | residue (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 41.9; odd/even depths differ by 8.6σ; odd/even depths differ by 8.5σ (689 and 181 ppm): an eclipsing binary at 198.9026 d?; secondary eclipse at phase 0.503, 60% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

