# Kepler-1178

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158729099 | 12 | 30 min, 2 min | 171,272 | 2458683 to 2460559 |
| Kepler | kplr009334893 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1178 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 9) | — | 0.01009 +0.00070 −0.00070 | 89.40 +0.20 −0.14 | 0.558 +0.101 −0.173 | 52.78 +2.97 −2.66 | 3.868 +0.306 −0.276 | 102 +15 −14 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455683.40159 ± 0.00407, P 31.8062590 ± 0.000307 d, 102 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1178 b folded, Kepler](figures/Kepler-1178_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1178 b subtracted; 170,431 points over 1875.84 d, white noise 8465 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.80837 d | 4759 | 2.46 | 6.965 | 4 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 18, -2.8σ; another planet's transit or a gap's edge?)) |
| 88.41836 d | 5031 | 2.45 | 6.94 | 3 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 8, -3.0σ; another planet's transit or a gap's edge?)) |
| 58.94558 d | 5031 | 2.45 | 6.94 | 3 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 12, -3.0σ; another planet's transit or a gap's edge?)) |
| 82.36035 d | 3919 | 2.27 | 6.523 | 4 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 19, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (5664 and 2046 ppm): an eclipsing binary at 164.7207 d?) |
| 79.65758 d | 2614 | 7.35 | 5.845 | 4 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1178 b subtracted; 64,551 points over 1459.45 d, white noise 174 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.78. Listed: 16.66725 d (128.8 ppm, SNR 14.23, 81 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.66725 d | 128.8 | 2.72 | 14.23 | 81 | threshold (inconsistent depths: χ²/dof 2.1) |
| 33.33471 d | 149.2 | 2.79 | 11.93 | 42 | alias (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.500, 73% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 99.536 d | 255.7 | 2.27 | 10.11 | 13 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 23.3; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (430 and 126 ppm): an eclipsing binary at 199.0720 d?) |
| 50.00024 d | 157.8 | 2.33 | 9.547 | 28 | alias (secondary eclipse at phase 0.333, 84% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 2.472415 d | 41 | 1.83 | 9.453 | 531 | threshold (inconsistent depths: χ²/dof 1.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

