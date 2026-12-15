# Kepler-142

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27394293 | 11 | 30 min, 10 min, 2 min, 3 min | 110,052 | 2458683 to 2460559 |
| Kepler | kplr010982872 | 29 | 29 min, 59 s | 787,887 | 2454954 to 2456424 |

## Kepler-142 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 138 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 572 | folded (SNR 69.9) | — | 0.01381 +0.00031 −0.00032 | 87.57 +1.41 −1.28 | 0.256 +0.121 −0.146 | 5.99 +0.18 −0.19 | 2.532 +0.045 −0.040 | 191 +9 −9 | ok, 138 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 617 transits folded at one period: T0 2455689.68034 ± 0.00216, P 2.0241419 ± 0.0000103 d, 214 ppm in the fold.

Kepler fit: 138 of 552 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-142 b folded, Kepler](figures/Kepler-142_b_kepler_fold.svg)

## Kepler-142 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | not recovered (fold SNR 4.5) | — | — | — | — | — | — | — | not run |
| Kepler | 247 | 235 | 6.76 | 0.02054 +0.00027 −0.00028 | 88.34 +0.79 −0.60 | 0.311 +0.095 −0.143 | 10.70 +0.39 −0.39 | 3.309 +0.024 −0.022 | 422 +11 −12 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.5; 7.1 and above the same search at other phases are needed).

Kepler fit: 79 of 235 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 235 times over 4.0 yr; T0 2455736.638273 ± 0.000277, P 4.76170402 ± 3.1e-6 d; χ²ᵣ 0.9926, scatter 8.392 min (median error 6.76 min). No flag.

No period stands out in the O − C.

Period change (not significant): 230.2 ± 500 ms/yr (ΔBIC 5.247).

![O − C of Kepler-142 c](figures/Kepler-142_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-142 c folded, Kepler](figures/Kepler-142_c_kepler_fold.svg)

## Kepler-142 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | folded (SNR 18.4) | — | 0.01135 +0.00032 −0.00034 | 89.86 +0.09 −0.14 | 0.103 +0.101 −0.069 | 42.64 +0.88 −0.88 | 7.492 +0.161 −0.135 | 129 +7 −7 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455692.44979 ± 0.00684, P 41.8086948 ± 0.000674 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-142 d folded, Kepler](figures/Kepler-142_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-142 b, Kepler-142 c, Kepler-142 d subtracted; 109,504 points over 1875.84 d, white noise 4684 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.97951 d | 169100 | 0.404 | 58.94 | 1 | residue (1 transit with data) |
| 64.32877 d | 79340 | 0.404 | 40.7 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 33.6σ; another planet's transit or a gap's edge?)) |
| 98.40047 d | 78730 | 0.404 | 40.48 | 1 | residue (1 transit with data) |
| 79.08034 d | 77970 | 0.404 | 40.21 | 0 | residue (0 transits with data; odd/even depths differ by 45.2σ (179835 and 6250 ppm): an eclipsing binary at 158.1607 d?) |
| 74.24717 d | 78750 | 0.404 | 39.72 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 31.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 43.3σ; odd/even depths differ by 46.3σ (400 and 178414 ppm): an eclipsing binary at 148.4943 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-142 b, Kepler-142 c, Kepler-142 d subtracted; 785,677 points over 1470.43 d, white noise 128.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.761739 d | 25.45 | 5.67 | 8.836 | 247 | residue (inconsistent depths: χ²/dof 3.0) |
| 9.523133 d | 32.38 | 6.57 | 8.618 | 123 | residue (inconsistent depths: χ²/dof 2.6) |
| 90.48464 d | 143.5 | 3.08 | 8.304 | 13 | threshold (secondary eclipse at phase 0.105, 88% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 19.04622 d | 37.59 | 6.73 | 7.111 | 61 | residue (one transit deviates (epoch 13, -3.8σ; another planet's transit or a gap's edge?)) |
| 79.04207 d | 61.62 | 10.8 | 7.027 | 14 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 9, 9.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

