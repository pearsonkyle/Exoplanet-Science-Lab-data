# Kepler-784

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272078218 | 10 | 30 min, 2 min | 145,386 | 2458683 to 2460559 |
| Kepler | kplr010350571 | 15 | 29 min, 59 s | 127,138 | 2454954 to 2456424 |

## Kepler-784 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 9.4) | — | 0.00827 +0.00049 −0.00049 | 87.10 +0.31 −0.30 | 0.726 +0.054 −0.062 | 14.30 +0.63 −0.55 | 11.844 +0.827 −0.958 | 68 +8 −8 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455702.67042 ± 0.00924, P 31.5917126 ± 0.000687 d, 69 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-784 b folded, Kepler](figures/Kepler-784_b_kepler_fold.svg)

## Kepler-784 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 13) | — | 0.00857 +0.00034 −0.00033 | 86.17 +0.44 −0.45 | 0.640 +0.049 −0.055 | 9.57 +0.42 −0.40 | 10.762 +0.315 −0.464 | 73 +6 −6 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 63 transits folded at one period: T0 2455687.26235 ± 0.00849, P 17.1570776 ± 0.000343 d, 67.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-784 c folded, Kepler](figures/Kepler-784_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-784 b, Kepler-784 c subtracted; 144,547 points over 1875.84 d, white noise 5715 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.93296 d | 2171 | 8.96 | 7.397 | 3 | candidate |
| 74.29658 d | 7584 | 1.49 | 7.216 | 2 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 87.61692 d | 2541 | 5.89 | 7.182 | 3 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |
| 65.88807 d | 3663 | 5.89 | 7.115 | 2 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |
| 75.12582 d | 2884 | 2.51 | 6.532 | 4 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-784 b, Kepler-784 c subtracted; 126,588 points over 1470.43 d, white noise 136 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.0967 d | 92.7 | 8.67 | 6.767 | 9 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 10, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (21 and 130 ppm): an eclipsing binary at 194.1934 d?) |
| 59.98874 d | 64.88 | 9.2 | 6.696 | 16 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 17, 5.5σ; another planet's transit or a gap's edge?)) |
| 95.07176 d | 126 | 4.31 | 6.26 | 10 | candidate (one transit deviates (epoch 10, 4.0σ; another planet's transit or a gap's edge?)) |
| 38.84794 d | 52.18 | 8.04 | 6.204 | 25 | alias (one transit deviates (epoch 26, 5.4σ; another planet's transit or a gap's edge?)) |
| 74.23513 d | 219 | 0.939 | 6.073 | 1 |  (1 transit with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

