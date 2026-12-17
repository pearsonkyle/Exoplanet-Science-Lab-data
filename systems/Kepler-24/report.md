# Kepler-24

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122376177 | 3 | 2 min | 53,063 | 2460313 to 2460533 |
| Kepler | kplr003231341 | 26 | 29 min, 59 s | 703,997 | 2454965 to 2456424 |

## Kepler-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | folded (SNR 25.7) | — | 0.01721 +0.00049 −0.00052 | 89.42 +0.42 −0.61 | 0.147 +0.145 −0.105 | 14.27 +0.56 −0.56 | 4.346 +0.179 −0.154 | 296 +17 −18 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 158 transits folded at one period: T0 2455690.34171 ± 0.00323, P 8.1450921 ± 0.0000625 d, 332 ppm in the fold.

Kepler fit: 74 of 148 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-24 b folded, Kepler](figures/Kepler-24_b_kepler_fold.svg)

## Kepler-24 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 1.6) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 25.9) | — | 0.01926 +0.00071 −0.00057 | 89.21 +0.49 −0.52 | 0.274 +0.164 −0.166 | 19.94 +0.71 −0.89 | 4.634 +0.115 −0.262 | 371 +28 −22 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455698.26150 ± 0.00405, P 12.3335311 ± 0.000119 d, 362 ppm in the fold.

Kepler fit: 49 of 98 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-24 c folded, Kepler](figures/Kepler-24_c_kepler_fold.svg)

## Kepler-24 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 277 | folded (SNR 13.5) | — | 0.01279 +0.00064 −0.00068 | 87.07 +0.90 −0.73 | 0.502 +0.098 −0.137 | 9.85 +0.56 −0.51 | 2.909 +0.109 −0.134 | 164 +17 −17 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 298 transits folded at one period: T0 2455695.85321 ± 0.00256, P 4.2443498 ± 0.0000258 d, 140 ppm in the fold.

Kepler fit: 137 of 273 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-24 d folded, Kepler](figures/Kepler-24_d_kepler_fold.svg)

## Kepler-24 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 15.1) | — | 0.01984 +0.00088 −0.00081 | 88.25 +0.14 −0.16 | 0.810 +0.032 −0.033 | 26.49 +1.36 −1.32 | 3.397 +0.156 −0.202 | 394 +36 −31 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455699.68565 ± 0.0027, P 18.9984807 ± 0.000122 d, 316 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-24 e folded, Kepler](figures/Kepler-24_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-24 b, Kepler-24 c, Kepler-24 d, Kepler-24 e subtracted; 52,762 points over 220.276 d, white noise 30260 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.85. Listed: 45.51053 d (36840 ppm, SNR 12.5, 2 transits); 13.93083 d (8704 ppm, SNR 7.872, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.51053 d | 36840 | 1.89 | 12.5 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.0σ (15352 and 47178 ppm): an eclipsing binary at 91.0211 d?) |
| 40.9236 d | 32130 | 1.6 | 11.8 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (13976 and 49844 ppm): an eclipsing binary at 81.8472 d?) |
| 20.1339 d | 29230 | 1.77 | 11.26 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |
| 34.10721 d | 31830 | 1.45 | 11.23 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.3σ (4552 and 40330 ppm): an eclipsing binary at 68.2144 d?) |
| 29.23399 d | 31600 | 1.44 | 11.11 | 3 | alias (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 27.3; odd/even depths differ by 7.1σ; odd/even depths differ by 7.0σ (10882 and 50801 ppm): an eclipsing binary at 58.4680 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-24 b, Kepler-24 c, Kepler-24 d, Kepler-24 e subtracted; 702,147 points over 1459.46 d, white noise 411.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.09406 d | 184.4 | 1.96 | 6.161 | 53 | alias (one transit deviates (epoch 40, 4.2σ; another planet's transit or a gap's edge?)) |
| 97.56721 d | 200.2 | 6.01 | 6.046 | 13 | candidate (one transit deviates (epoch 14, 4.1σ; another planet's transit or a gap's edge?)) |
| 14.9891 d | 163.3 | 1.31 | 5.614 | 61 | alias |
| 2.080938 d | 42.05 | 2.31 | 5.078 | 568 | alias |
| 2.457112 d | 80.52 | 0.718 | 5.071 | 187 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

