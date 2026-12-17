# Kepler-812

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299033074 | 11 | 30 min, 10 min, 2 min | 99,078 | 2458711 to 2460559 |
| Kepler | kplr010854768 | 17 | 29 min, 59 s | 105,799 | 2454965 to 2456424 |

## Kepler-812 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | folded (SNR 36.1) | — | 0.01608 +0.00042 −0.00038 | 87.47 +0.46 −0.45 | 0.585 +0.066 −0.079 | 13.29 +0.79 −0.78 | 4.828 +0.098 −0.083 | 259 +14 −12 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455698.88071 ± 0.00403, P 10.1171804 ± 0.0000968 d, 249 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-812 b folded, Kepler](figures/Kepler-812_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-812 b subtracted; 98,510 points over 1847.82 d, white noise 6959 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.88304 d | 4794 | 6.43 | 9.499 | 4 | alias (one transit deviates (epoch 9, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (8666 and 4001 ppm): an eclipsing binary at 149.7661 d?) |
| 80.22975 d | 4885 | 5.9 | 8.951 | 3 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 13, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ) |
| 87.47617 d | 3458 | 7.6 | 8.599 | 3 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 18, -2.7σ; another planet's transit or a gap's edge?)) |
| 88.48535 d | 4380 | 7 | 8.526 | 3 | alias (single event: one transit carries 73% of the SNR²) |
| 56.86158 d | 3131 | 7.6 | 7.432 | 4 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 10.1; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (5312 and 813 ppm): an eclipsing binary at 113.7232 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-812 b subtracted; 105,493 points over 1459.45 d, white noise 162.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.97657 d | 60.87 | 1.71 | 5.441 | 104 | alias |
| 9.956335 d | 57.28 | 1.6 | 5.408 | 120 | residue |
| 9.428005 d | 34.14 | 4.2 | 5.172 | 140 | unstable |
| 5.988309 d | 42.91 | 1.47 | 5.097 | 207 | candidate |
| 7.119882 d | 33.26 | 3.12 | 4.962 | 177 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

