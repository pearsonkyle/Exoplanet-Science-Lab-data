# Kepler-384

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158114249 | 9 | 30 min, 10 min, 2 min | 86,092 | 2458683 to 2460559 |
| Kepler | kplr008611832 | 25 | 29 min, 59 s | 641,607 | 2454965 to 2456391 |

## Kepler-384 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 14.4) | — | 0.01038 +0.00037 −0.00041 | 87.83 +0.17 −0.18 | 0.740 +0.030 −0.034 | 19.56 +0.83 −0.79 | 6.088 +0.179 −0.169 | 108 +8 −8 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455673.91471 ± 0.00483, P 22.5960624 ± 0.000265 d, 90.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-384 b folded, Kepler](figures/Kepler-384_b_kepler_fold.svg)

## Kepler-384 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 12.1) | — | 0.01317 +0.00069 −0.00064 | 88.31 +0.08 −0.07 | 0.915 +0.009 −0.010 | 31.02 +1.25 −1.15 | 4.860 +0.169 −0.156 | 173 +19 −16 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455655.47669 ± 0.00404, P 45.3486581 ± 0.000445 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-384 c folded, Kepler](figures/Kepler-384_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-384 b, Kepler-384 c subtracted; 85,699 points over 1875.84 d, white noise 5951 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.54298 d | 9102 | 1.55 | 7.662 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 11, -3.1σ; another planet's transit or a gap's edge?)) |
| 94.31404 d | 9951 | 1.43 | 7.657 | 3 | alias (single event: one transit carries 70% of the SNR²) |
| 95.34457 d | 10860 | 1.43 | 7.553 | 1 |  (1 transit with data) |
| 75.48345 d | 10030 | 1.43 | 7.342 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 89.32936 d | 10330 | 1.43 | 7.299 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-384 b, Kepler-384 c subtracted; 639,487 points over 1426.42 d, white noise 148.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Listed: 99.77869 d (211.7 ppm, SNR 8.955, 11 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77869 d | 211.7 | 2.11 | 8.955 | 11 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 29.7) |
| 97.70787 d | 207.8 | 2.09 | 8.335 | 10 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 10, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (80 and 310 ppm): an eclipsing binary at 195.4157 d?) |
| 89.21254 d | 157.6 | 2.61 | 8.101 | 13 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (229 and 76 ppm): an eclipsing binary at 178.4251 d?) |
| 56.62088 d | 139.2 | 2.24 | 7.955 | 20 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 18, 15.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (61 and 220 ppm): an eclipsing binary at 113.2418 d?) |
| 67.31372 d | 128.6 | 2.47 | 7.87 | 19 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 15, 15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.5σ (215 and 66 ppm): an eclipsing binary at 134.6274 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

