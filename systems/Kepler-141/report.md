# Kepler-141

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273681580 | 10 | 30 min, 2 min, 3 min | 136,810 | 2458683 to 2460559 |
| Kepler | kplr010552611 | 16 | 29 min, 59 s | 206,258 | 2454954 to 2456424 |

## Kepler-141 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 294 | folded (SNR 11.7) | — | 0.00716 +0.00041 −0.00043 | 89.26 +0.47 −0.74 | 0.136 +0.137 −0.087 | 10.55 +0.29 −0.29 | 2.229 +0.068 −0.069 | 51 +6 −6 | ok, 154 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 318 transits folded at one period: T0 2455689.71353 ± 0.00206, P 3.1076392 ± 0.0000151 d, 52.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-141 b folded, Kepler](figures/Kepler-141_b_kepler_fold.svg)

## Kepler-141 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 42.4) | — | 0.01554 +0.00025 −0.00027 | 89.70 +0.21 −0.31 | 0.095 +0.094 −0.065 | 17.81 +0.34 −0.32 | 3.029 +0.048 −0.053 | 241 +8 −8 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 144 transits folded at one period: T0 2455687.60548 ± 0.00259, P 7.0106384 ± 0.0000428 d, 263 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-141 c folded, Kepler](figures/Kepler-141_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-141 b, Kepler-141 c subtracted; 136,200 points over 1875.84 d, white noise 5680 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6075724 d | 507 | 1.28 | 8.271 | 375 | threshold |
| 0.8100934 d | 568.2 | 1.19 | 7.741 | 273 | threshold |
| 84.82252 d | 5027 | 2.99 | 7.155 | 2 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (3908 and 16508 ppm): an eclipsing binary at 169.6450 d?) |
| 68.86464 d | 4441 | 3.28 | 7.007 | 2 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?)) |
| 82.97996 d | 4671 | 2.99 | 6.928 | 2 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-141 b, Kepler-141 c subtracted; 205,628 points over 1470.43 d, white noise 144.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.99502 d | 155.7 | 1.74 | 6.359 | 14 | candidate |
| 65.36173 d | 85.73 | 4.35 | 5.882 | 14 | alias (one transit deviates (epoch 2, 3.6σ; another planet's transit or a gap's edge?)) |
| 61.86049 d | 75.39 | 4.28 | 5.322 | 16 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 2, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (38 and 128 ppm): an eclipsing binary at 123.7210 d?) |
| 67.2759 d | 122.5 | 2.02 | 5.273 | 13 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 21, 5.8σ; another planet's transit or a gap's edge?)) |
| 77.18969 d | 79.57 | 4.6 | 5.141 | 12 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

