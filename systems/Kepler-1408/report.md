# Kepler-1408

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123496782 | 12 | 30 min, 2 min | 172,348 | 2458683 to 2460559 |
| Kepler | kplr009070666 | 4 | 29 min | 17,199 | 2455093 to 2456304 |

## Kepler-1408 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 97 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 12.7) | — | 0.00616 +0.00029 −0.00025 | 87.03 +2.01 −3.24 | 0.272 +0.239 −0.180 | 5.17 +0.33 −0.51 | 4.254 +0.235 −0.182 | 38 +4 −3 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 128 transits folded at one period: T0 2455699.25775 ± 0.00381, P 2.9979274 ± 0.0000327 d, 36.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1408 b folded, Kepler](figures/Kepler-1408_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1408 b subtracted; 171,645 points over 1875.82 d, white noise 2380 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.64. Listed: 92.71221 d (4648 ppm, SNR 23.13, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.71221 d | 4648 | 3 | 23.13 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, -13.1σ; another planet's transit or a gap's edge?)) |
| 95.19661 d | 4464 | 2.99 | 22.77 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 13.6σ; another planet's transit or a gap's edge?)) |
| 97.16789 d | 4863 | 2.49 | 21.9 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 13.9σ; another planet's transit or a gap's edge?)) |
| 67.92903 d | 3419 | 2.93 | 20.28 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 17.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.8σ; odd/even depths differ by 22.6σ (9140 and 778 ppm): an eclipsing binary at 135.8581 d?) |
| 81.67156 d | 3383 | 2.76 | 19.04 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 12, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.8σ; odd/even depths differ by 9.8σ (881 and 4596 ppm): an eclipsing binary at 163.3431 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1408 b subtracted; 17,155 points over 1210.85 d, white noise 74.75 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.02071 d | 101 | 2.48 | 6.599 | 7 | alias |
| 77.56582 d | 144.3 | 2.1 | 6.512 | 4 | candidate |
| 96.95567 d | 162.6 | 1.94 | 6.418 | 3 | candidate |
| 64.63478 d | 105 | 2.94 | 6.354 | 5 | candidate |
| 16.03773 d | 39.46 | 2.71 | 4.907 | 23 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
