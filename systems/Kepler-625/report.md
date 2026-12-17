# Kepler-625

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137414304 | 8 | 30 min, 10 min, 2 min | 70,719 | 2458683 to 2460559 |
| Kepler | kplr004563268 | 16 | 29 min, 59 s | 86,461 | 2454965 to 2456424 |

## Kepler-625 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 157 | folded (SNR 71) | — | 0.01954 +0.00035 −0.00033 | 86.55 +0.26 −0.29 | 0.706 +0.031 −0.031 | 11.75 +0.45 −0.46 | 3.719 +0.060 −0.070 | 382 +14 −13 | ok, 160 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 175 transits folded at one period: T0 2455691.34106 ± 0.0031, P 7.7519288 ± 0.0000571 d, 342 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-625 b folded, Kepler](figures/Kepler-625_b_kepler_fold.svg)

## Kepler-625 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 294 | folded (SNR 26.3) | — | 0.01007 +0.00028 −0.00029 | 85.92 +0.62 −0.55 | 0.561 +0.056 −0.071 | 7.88 +0.32 −0.29 | 3.412 +0.095 −0.110 | 101 +6 −6 | ok, 297 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 326 transits folded at one period: T0 2455693.97884 ± 0.00278, P 4.1653773 ± 0.0000275 d, 95 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-625 c folded, Kepler](figures/Kepler-625_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-625 b, Kepler-625 c subtracted; 70,374 points over 1875.84 d, white noise 6677 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.89456 d | 55820 | 8.12 | 21.3 | 1 |  (1 transit with data) |
| 75.56785 d | 139600 | 0.974 | 19.01 | 0 |  (0 transits with data) |
| 54.45878 d | 14140 | 8.29 | 13.94 | 3 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 157.1; odd/even depths differ by 10.0σ; odd/even depths differ by 9.7σ (1881 and 22158 ppm): an eclipsing binary at 108.9176 d?) |
| 88.16995 d | 12820 | 8.29 | 13.25 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 166.6) |
| 59.72761 d | 11360 | 8.29 | 13 | 3 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 166.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-625 b, Kepler-625 c subtracted; 86,200 points over 1459.45 d, white noise 134.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.34444 d | 104.4 | 3.82 | 7.388 | 15 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?)) |
| 64.75189 d | 68.03 | 6.42 | 6.643 | 17 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 8.9σ; another planet's transit or a gap's edge?)) |
| 72.78044 d | 73.48 | 4.79 | 6.271 | 19 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 7.9σ; another planet's transit or a gap's edge?)) |
| 90.79483 d | 72.31 | 6.61 | 5.642 | 11 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 12.69738 d | 36.63 | 2.91 | 5.633 | 99 | candidate (one transit deviates (epoch 4, 7.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

