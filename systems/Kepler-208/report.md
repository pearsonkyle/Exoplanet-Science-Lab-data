# Kepler-208

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270781284 | 10 | 30 min, 2 min | 150,475 | 2458683 to 2460559 |
| Kepler | kplr007040629 | 24 | 29 min, 59 s | 612,286 | 2454965 to 2456424 |

## Kepler-208 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 268 | folded (SNR 33.8) | — | 0.01088 +0.00030 −0.00029 | 88.36 +0.99 −0.84 | 0.268 +0.124 −0.158 | 9.35 +0.30 −0.34 | 3.363 +0.060 −0.061 | 118 +7 −6 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 294 transits folded at one period: T0 2455693.01041 ± 0.00287, P 4.2286759 ± 0.0000288 d, 124 ppm in the fold.

Kepler fit: 136 of 271 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-208 b folded, Kepler](figures/Kepler-208_b_kepler_fold.svg)

## Kepler-208 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 21.6) | — | 0.01040 +0.00044 −0.00041 | 87.73 +0.49 −0.39 | 0.537 +0.076 −0.099 | 13.61 +0.60 −0.52 | 3.606 +0.138 −0.192 | 108 +9 −8 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 167 transits folded at one period: T0 2455697.50766 ± 0.00337, P 7.4666245 ± 0.0000597 d, 98.2 ppm in the fold.

Kepler fit: 79 of 158 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-208 c folded, Kepler](figures/Kepler-208_c_kepler_fold.svg)

## Kepler-208 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 104 | folded (SNR 13.9) | — | 0.00840 +0.00039 −0.00040 | 88.72 +0.69 −0.48 | 0.401 +0.134 −0.221 | 17.78 +0.70 −0.65 | 4.367 +0.355 −0.232 | 71 +7 −6 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455690.98883 ± 0.00374, P 11.1317519 ± 0.0000987 d, 72.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-208 d folded, Kepler](figures/Kepler-208_d_kepler_fold.svg)

## Kepler-208 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 4.9) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 16.1) | — | 0.01146 +0.00039 −0.00039 | 88.18 +0.16 −0.15 | 0.724 +0.035 −0.037 | 22.83 +0.96 −0.87 | 3.827 +0.140 −0.115 | 131 +9 −9 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455692.95030 ± 0.00333, P 16.2595202 ± 0.000129 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-208 e folded, Kepler](figures/Kepler-208_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-208 b, Kepler-208 c, Kepler-208 d, Kepler-208 e subtracted; 149,907 points over 1875.84 d, white noise 6821 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.63466 d | 2878 | 2.26 | 6.884 | 7 | candidate |
| 47.04554 d | 2037 | 5.32 | 6.644 | 5 | alias |
| 83.1271 d | 4143 | 2.69 | 6.353 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 60.05408 d | 2484 | 3.13 | 6.176 | 5 | candidate |
| 79.49481 d | 4777 | 2.08 | 6.06 | 2 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-208 b, Kepler-208 c, Kepler-208 d, Kepler-208 e subtracted; 610,283 points over 1459.46 d, white noise 140.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.76402 d | 154.2 | 2.7 | 7.724 | 12 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 19.0; odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (275 and 51 ppm): an eclipsing binary at 197.5280 d?) |
| 65.82838 d | 117.1 | 2.55 | 7.198 | 19 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 12.6) |
| 83.11213 d | 80.79 | 5.52 | 6.613 | 14 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 14.0; odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (161 and 20 ppm): an eclipsing binary at 166.2243 d?) |
| 11.12944 d | 45.19 | 2.59 | 6.594 | 104 | residue |
| 80.8114 d | 95.71 | 3.95 | 6.366 | 14 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 14, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (49 and 154 ppm): an eclipsing binary at 161.6228 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

