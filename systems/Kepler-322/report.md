# Kepler-322

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123313142 | 7 | 30 min, 10 min, 2 min | 32,702 | 2458683 to 2460340 |
| Kepler | kplr008277797 | 18 | 29 min, 59 s | 99,194 | 2454954 to 2456424 |

## Kepler-322 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 106 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 771 | folded (SNR 24.9) | — | 0.00882 +0.00561 −0.00427 | 79.45 +2.86 −2.94 | 1.271 +0.360 −0.344 | 6.99 +0.28 −0.24 | 0.000 +0.728 −0.000 | 78 +130 −57 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 819 transits folded at one period: T0 2455689.59370 ± 0.00149, P 1.6539045 ± 0.0000058 d, 106 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-322 b folded, Kepler](figures/Kepler-322_b_kepler_fold.svg)

## Kepler-322 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 3.62) | — | — | — | — | — | — | — | not run |
| Kepler | 295 | folded (SNR 44.8) | — | 0.01633 +0.00028 −0.00031 | 89.35 +0.47 −0.59 | 0.151 +0.128 −0.108 | 13.20 +0.28 −0.33 | 2.510 +0.050 −0.040 | 267 +9 −10 | ok, 273 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 315 transits folded at one period: T0 2455690.16722 ± 0.00196, P 4.3372241 ± 0.0000201 d, 296 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-322 c folded, Kepler](figures/Kepler-322_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-322 b, Kepler-322 c subtracted; 32,513 points over 1656.16 d, white noise 4541 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.65177 d | 15810 | 1.17 | 11.11 | 2 | candidate (single event: one transit carries 72% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (20858 and 11935 ppm): an eclipsing binary at 89.3035 d?) |
| 78.89882 d | 13170 | 2.28 | 10.33 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?)) |
| 85.46187 d | 12770 | 1.93 | 10.24 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 3, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (19112 and 6654 ppm): an eclipsing binary at 170.9237 d?) |
| 90.26744 d | 13080 | 1.75 | 10.07 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, -3.6σ; another planet's transit or a gap's edge?)) |
| 49.35197 d | 11430 | 2.27 | 9.697 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 6, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (5161 and 18496 ppm): an eclipsing binary at 98.7039 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-322 b, Kepler-322 c subtracted; 98,816 points over 1470.43 d, white noise 164.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.73996 d | 267.8 | 4.77 | 12.98 | 16 | residue (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 37.5; odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (120 and 394 ppm): an eclipsing binary at 173.4799 d?) |
| 95.40595 d | 277.3 | 4.92 | 12.85 | 14 | residue (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 43.0; odd/even depths differ by 5.7σ; odd/even depths differ by 5.6σ (133 and 379 ppm): an eclipsing binary at 190.8119 d?; secondary eclipse at phase 0.182, 60% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 0.8644973 d | 19.51 | 5.95 | 10.27 | 1482 | threshold (inconsistent depths: χ²/dof 2.2) |
| 1.814288 d | 23.45 | 7.89 | 9.848 | 714 | threshold (inconsistent depths: χ²/dof 2.8) |
| 12.68054 d | 65.31 | 7.06 | 9.781 | 101 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 8.0; secondary eclipse at phase 0.568, 80% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

