# Kepler-633

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138969239 | 10 | 30 min, 2 min | 149,836 | 2458683 to 2460559 |
| Kepler | kplr005374854 | 18 | 29 min, 59 s | 265,914 | 2454965 to 2456424 |

## Kepler-633 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 24.9) | — | 0.01344 +0.00064 −0.00065 | 87.44 +1.04 −0.82 | 0.725 +0.089 −0.196 | 16.24 +3.63 −2.48 | 2.844 +0.061 −0.058 | 181 +18 −17 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455692.64348 ± 0.00234, P 8.5034023 ± 0.0000472 d, 163 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-633 b folded, Kepler](figures/Kepler-633_b_kepler_fold.svg)

## Kepler-633 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 24.3) | — | 0.01266 +0.00028 −0.00027 | 89.61 +0.26 −0.40 | 0.161 +0.155 −0.108 | 23.64 +0.61 −0.85 | 7.642 +0.151 −0.137 | 160 +7 −7 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455702.46291 ± 0.00689, P 23.7831736 ± 0.000389 d, 158 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-633 c folded, Kepler](figures/Kepler-633_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-633 b, Kepler-633 c subtracted; 149,258 points over 1875.84 d, white noise 10570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 23.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.47616 d | 269000 | 2.07 | 84.49 | 1 | threshold (1 transit with data) |
| 95.36845 d | 127400 | 0.656 | 50.24 | 1 | threshold (1 transit with data) |
| 84.46357 d | 109000 | 0.712 | 47.93 | 1 | threshold (1 transit with data) |
| 75.59292 d | 112500 | 0.666 | 47.67 | 1 | threshold (1 transit with data) |
| 72.5692 d | 108000 | 0.724 | 47.62 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-633 b, Kepler-633 c subtracted; 265,114 points over 1459.45 d, white noise 156 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.51848 d | 98.79 | 6.38 | 7.068 | 12 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (151 and 61 ppm): an eclipsing binary at 171.0370 d?) |
| 94.9335 d | 116.9 | 4.73 | 7.051 | 11 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 6, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.9σ (70 and 204 ppm): an eclipsing binary at 189.8670 d?) |
| 92.55458 d | 103.3 | 5.54 | 6.852 | 12 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 6, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.7σ (42 and 183 ppm): an eclipsing binary at 185.1092 d?) |
| 83.09356 d | 88.93 | 6.55 | 6.796 | 13 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 7, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (136 and 54 ppm): an eclipsing binary at 166.1871 d?) |
| 5.39391 d | 58.68 | 0.656 | 5.58 | 27 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

