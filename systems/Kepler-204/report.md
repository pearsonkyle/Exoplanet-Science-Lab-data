# Kepler-204

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120495446 | 8 | 30 min, 2 min, 3 min | 117,221 | 2458683 to 2460533 |
| Kepler | kplr006347299 | 12 | 29 min, 59 s | 84,593 | 2454965 to 2456391 |

## Kepler-204 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | folded (SNR 32.9) | — | 0.01799 +0.00040 −0.00045 | 88.95 +0.26 −0.19 | 0.458 +0.065 −0.106 | 25.08 +1.01 −0.89 | 3.981 +0.099 −0.065 | 324 +15 −16 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455684.83245 ± 0.00356, P 14.4009497 ± 0.000125 d, 312 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-204 b folded, Kepler](figures/Kepler-204_b_kepler_fold.svg)

## Kepler-204 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.43) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 12.9) | — | 0.01215 +0.00064 −0.00062 | 89.30 +0.37 −0.20 | 0.452 +0.118 −0.233 | 36.84 +1.42 −1.27 | 4.795 +0.367 −0.294 | 148 +16 −15 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455681.00527 ± 0.00398, P 25.6616039 ± 0.000248 d, 145 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-204 c folded, Kepler](figures/Kepler-204_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-204 b, Kepler-204 c subtracted; 116,732 points over 1849.77 d, white noise 9276 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.04099 d | 13260 | 1.96 | 6.621 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 97.48935 d | 12790 | 1.62 | 6.223 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 99.8758 d | 6610 | 2.57 | 6.091 | 2 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 16, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (4441 and 13638 ppm): an eclipsing binary at 199.7516 d?) |
| 32.85355 d | 3549 | 3.04 | 5.958 | 5 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 50, 4.2σ; another planet's transit or a gap's edge?)) |
| 92.24715 d | 9610 | 2.56 | 5.83 | 2 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-204 b, Kepler-204 c subtracted; 84,309 points over 1426.41 d, white noise 171.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.81757 d | 156.6 | 3.28 | 6.096 | 12 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 6, 6.2σ; another planet's transit or a gap's edge?)) |
| 38.61686 d | 90.86 | 4.08 | 6.084 | 25 | alias |
| 86.04419 d | 172.2 | 2.67 | 5.984 | 11 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 5, 7.1σ; another planet's transit or a gap's edge?)) |
| 61.34263 d | 185.6 | 1.81 | 5.796 | 13 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 7, 7.0σ; another planet's transit or a gap's edge?)) |
| 70.01089 d | 162.8 | 2.29 | 5.67 | 14 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 6, 7.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

