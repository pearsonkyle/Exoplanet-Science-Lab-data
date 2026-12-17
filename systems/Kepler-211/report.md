# Kepler-211

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352007758 | 11 | 30 min, 2 min | 159,128 | 2458683 to 2460533 |
| Kepler | kplr007509886 | 17 | 29 min, 59 s | 133,614 | 2454954 to 2456424 |

## Kepler-211 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |
| Kepler | 276 | folded (SNR 28.9) | — | 0.01287 +0.00045 −0.00042 | 88.65 +0.73 −0.51 | 0.318 +0.108 −0.173 | 13.43 +0.44 −0.43 | 2.260 +0.066 −0.060 | 166 +12 −11 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 304 transits folded at one period: T0 2455689.26173 ± 0.00166, P 4.1385355 ± 0.0000161 d, 200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-211 b folded, Kepler](figures/Kepler-211_b_kepler_fold.svg)

## Kepler-211 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 191 | folded (SNR 21.3) | — | 0.01409 +0.00096 −0.00106 | 87.89 +0.40 −0.29 | 0.630 +0.076 −0.111 | 17.16 +0.61 −0.52 | 2.136 +0.187 −0.167 | 199 +28 −29 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 210 transits folded at one period: T0 2455688.16688 ± 0.00162, P 6.0404779 ± 0.000023 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-211 c folded, Kepler](figures/Kepler-211_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-211 b, Kepler-211 c subtracted; 158,465 points over 1849.77 d, white noise 5271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.01017 d | 6800 | 3.65 | 11.67 | 2 | alias (single event: one transit carries 88% of the SNR²; odd/even depths differ by 3.1σ (8594 and 4495 ppm): an eclipsing binary at 198.0203 d?) |
| 66.1432 d | 6110 | 2.39 | 11.63 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 16, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (3960 and 8659 ppm): an eclipsing binary at 132.2864 d?) |
| 83.80687 d | 7632 | 2.4 | 11.6 | 2 | alias (single event: one transit carries 89% of the SNR²) |
| 97.68155 d | 4550 | 3.96 | 11.11 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 7, -4.6σ; another planet's transit or a gap's edge?)) |
| 56.15028 d | 5409 | 2.84 | 10.92 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 19, 3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-211 b, Kepler-211 c subtracted; 133,022 points over 1470.43 d, white noise 128.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.37938 d | 307.1 | 7.63 | 19.82 | 29 | threshold (inconsistent depths: χ²/dof 26.2; odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (365 and 252 ppm): an eclipsing binary at 82.7588 d?; secondary eclipse at phase 0.792, 77% of the transit's depth (SNR 15.1): a companion that bright is a star (eclipsing binary)) |
| 0.6570858 d | 39.2 | 5.7 | 18.38 | 1812 | threshold (inconsistent depths: χ²/dof 5.4) |
| 82.77342 d | 404.5 | 7.41 | 18.15 | 14 | alias (inconsistent depths: χ²/dof 25.8; secondary eclipse at phase 0.254, 92% of the transit's depth (SNR 16.8): a companion that bright is a star (eclipsing binary)) |
| 0.9627877 d | 42.05 | 7.65 | 17.53 | 1241 | threshold (inconsistent depths: χ²/dof 5.6) |
| 0.781085 d | 37.42 | 7.16 | 17.03 | 1535 | threshold (inconsistent depths: χ²/dof 5.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

