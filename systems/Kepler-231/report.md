# Kepler-231

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27006192 | 6 | 2 min | 97,460 | 2460313 to 2460584 |
| Kepler | kplr012066335 | 25 | 29 min, 59 s | 577,865 | 2454965 to 2456424 |

## Kepler-231 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | folded (SNR 23.8) | — | 0.03052 +0.00154 −0.00161 | 88.22 +0.13 −0.10 | 0.862 +0.023 −0.029 | 27.72 +1.27 −1.19 | 1.559 +0.108 −0.078 | 931 +96 −96 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455693.98695 ± 0.00122, P 10.0653097 ± 0.0000291 d, 752 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-231 b folded, Kepler](figures/Kepler-231_b_kepler_fold.svg)

## Kepler-231 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 30.9) | — | 0.03215 +0.00079 −0.00077 | 89.10 +0.10 −0.10 | 0.664 +0.044 −0.049 | 42.43 +2.08 −1.77 | 2.736 +0.072 −0.075 | 1033 +51 −49 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455694.27513 ± 0.00234, P 19.2714239 ± 0.000107 d, 953 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-231 c folded, Kepler](figures/Kepler-231_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-231 b, Kepler-231 c subtracted; 96,889 points over 271.472 d, white noise 25040 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.71. Listed: 74.49936 d (36560 ppm, SNR 12.02, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.49936 d | 36560 | 1.96 | 12.02 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 79.00391 d | 36470 | 1.52 | 11.49 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 94.12301 d | 31380 | 1.29 | 10.4 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -2.8σ; another planet's transit or a gap's edge?)) |
| 27.39877 d | 15500 | 1.27 | 7.383 | 4 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 8, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (4418 and 19278 ppm): an eclipsing binary at 54.7975 d?) |
| 32.66285 d | 24520 | 0.966 | 7.26 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-231 b, Kepler-231 c subtracted; 576,253 points over 1459.46 d, white noise 507.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.2627 d | 424.6 | 2.36 | 7.179 | 19 | threshold |
| 24.28223 d | 357.2 | 1.12 | 6.63 | 23 | candidate |
| 16.81516 d | 288.6 | 1.07 | 6.39 | 30 | alias |
| 6.846086 d | 201.8 | 0.797 | 5.899 | 52 | alias (one transit deviates (epoch 164, 3.8σ; another planet's transit or a gap's edge?)) |
| 5.434785 d | 151 | 1.11 | 5.845 | 114 | candidate (one transit deviates (epoch 261, -2.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

