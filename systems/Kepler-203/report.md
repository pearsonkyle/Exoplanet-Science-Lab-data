# Kepler-203

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169084431 | 8 | 30 min, 10 min, 2 min | 83,925 | 2458683 to 2460559 |
| Kepler | kplr006062088 | 20 | 29 min, 59 s | 274,625 | 2454965 to 2456424 |

## Kepler-203 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 400 | folded (SNR 72.6) | — | 0.02269 +0.00055 −0.00049 | 85.15 +0.32 −0.36 | 0.731 +0.029 −0.028 | 8.65 +0.30 −0.30 | 2.006 +0.049 −0.055 | 515 +25 −22 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 429 transits folded at one period: T0 2455695.27152 ± 0.00161, P 3.1626926 ± 0.0000121 d, 454 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-203 b folded, Kepler](figures/Kepler-203_b_kepler_fold.svg)

## Kepler-203 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 232 | folded (SNR 56.6) | — | 0.02289 +0.00053 −0.00052 | 86.35 +0.24 −0.21 | 0.784 +0.020 −0.026 | 12.31 +0.49 −0.40 | 2.187 +0.061 −0.038 | 524 +25 −24 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 254 transits folded at one period: T0 2455692.67949 ± 0.00184, P 5.3706271 ± 0.0000234 d, 435 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-203 c folded, Kepler](figures/Kepler-203_c_kepler_fold.svg)

## Kepler-203 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 1.82) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 15.6) | — | 0.01159 +0.00041 −0.00039 | 88.90 +0.41 −0.30 | 0.393 +0.093 −0.138 | 20.45 +0.79 −0.74 | 3.938 +0.108 −0.088 | 134 +10 −9 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455692.07072 ± 0.00329, P 11.3297732 ± 0.0000885 d, 129 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-203 d folded, Kepler](figures/Kepler-203_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-203 b, Kepler-203 c, Kepler-203 d subtracted; 83,537 points over 1875.84 d, white noise 8991 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.74985 d | 166100 | 2.01 | 28.79 | 1 |  (1 transit with data) |
| 99.23022 d | 33640 | 4.84 | 19.73 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.6σ; odd/even depths differ by 25.6σ (7262 and 104904 ppm): an eclipsing binary at 198.4604 d?) |
| 95.47613 d | 26300 | 8.73 | 19.37 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 20.5σ (7222 and 66217 ppm): an eclipsing binary at 190.9523 d?) |
| 98.15234 d | 65840 | 1.22 | 18.26 | 2 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 21.5σ (15240 and 185438 ppm): an eclipsing binary at 196.3047 d?) |
| 77.85683 d | 56340 | 1.41 | 16.75 | 2 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 18.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ (14235 and 56397 ppm): an eclipsing binary at 155.7137 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-203 b, Kepler-203 c, Kepler-203 d subtracted; 273,832 points over 1459.45 d, white noise 187 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.33594 d | 119 | 7.87 | 8.748 | 16 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 8.5; odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (56 and 171 ppm): an eclipsing binary at 158.6719 d?) |
| 99.17015 d | 126.8 | 7.22 | 7.963 | 13 | threshold (inconsistent depths: χ²/dof 8.2) |
| 83.66799 d | 93.39 | 11.1 | 7.607 | 14 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 1, 8.7σ; another planet's transit or a gap's edge?)) |
| 88.35941 d | 126.6 | 6.41 | 7.535 | 14 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 1, 8.5σ; another planet's transit or a gap's edge?)) |
| 37.53912 d | 72.35 | 7.53 | 7.506 | 35 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 4, 9.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

