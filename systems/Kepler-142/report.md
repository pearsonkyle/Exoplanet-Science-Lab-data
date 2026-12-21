# Kepler-142

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27394293 | 11 | 30 min, 10 min, 2 min, 3 min | 110,052 | 2458683 to 2460559 |
| Kepler | kplr010982872 | 29 | 29 min, 59 s | 787,887 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 4.746 ppt. ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-142 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 138 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 572 | folded (SNR 69.9) | — | 0.01385 +0.00031 −0.00028 | 87.66 +1.43 −1.21 | 0.246 +0.114 −0.149 | 5.98 +0.15 −0.19 | 2.549 +0.039 −0.037 | 192 +9 −8 | ok, 143 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 630 transits folded at one period: T0 2455689.68034 ± 0.00216, P 2.0241419 ± 0.0000103 d, 215 ppm in the fold.

Kepler fit: 143 of 571 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.912 +0.085 −0.085 g/cm³, every a/R★ from it): Rp/R★ 0.01372 +0.00059 −0.00058, i 87.18 +1.64 −1.50°, b 0.289 +0.142 −0.169, a/R★ 5.82 +0.18 −0.19.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 6177 m/s, mass < 38.48 M Jup (95%), e held.

![Kepler-142 b folded, Kepler](figures/Kepler-142_b_kepler_fold.svg)

## Kepler-142 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | not recovered (fold SNR 4.53) | — | — | — | — | — | — | — | not run |
| Kepler | 247 | 235 | 6.76 | 0.02054 +0.00027 −0.00028 | 88.34 +0.79 −0.60 | 0.311 +0.095 −0.143 | 10.70 +0.39 −0.39 | 3.309 +0.024 −0.022 | 422 +11 −12 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.53; 7.1 and above the same search at other phases are needed).

Kepler fit: 79 of 235 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 235 times over 4.0 yr; T0 2455736.638273 ± 0.000277, P 4.76170402 ± 3.1e-6 d; χ²ᵣ 0.9926, scatter 8.392 min (median error 6.76 min). No flag.

No period stands out in the O − C.

Period change (not significant): 230.2 ± 500 ms/yr (ΔBIC 5.247).

![O − C of Kepler-142 c](figures/Kepler-142_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.912 +0.085 −0.085 g/cm³, every a/R★ from it): Rp/R★ 0.02074 +0.00049 −0.00054, i 87.90 +0.63 −0.53°, b 0.379 +0.081 −0.110, a/R★ 10.30 +0.31 −0.33.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 3295 m/s, mass < 26.98 M Jup (95%), e held.

![Kepler-142 c folded, Kepler](figures/Kepler-142_c_kepler_fold.svg)

## Kepler-142 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | folded (SNR 18.5) | — | 0.01139 +0.00032 −0.00031 | 89.86 +0.09 −0.15 | 0.102 +0.110 −0.070 | 42.72 +0.89 −0.96 | 7.482 +0.159 −0.134 | 130 +7 −7 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455692.44979 ± 0.00684, P 41.8086948 ± 0.000674 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.912 +0.085 −0.085 g/cm³, every a/R★ from it): Rp/R★ 0.01245 +0.00058 −0.00056, i 89.83 +0.12 −0.17°, b 0.129 +0.131 −0.090, a/R★ 43.85 +1.32 −1.40.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 4250 m/s, mass < 75.96 M Jup (95%), e held.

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

**TESS + Kepler:** Kepler-142 b, Kepler-142 c, Kepler-142 d subtracted; 895,541 points over 5605.67 d, white noise 600.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.60662 d | 79.7 | 5.25 | 6.177 | 14 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 4, 5.6σ; another planet's transit or a gap's edge?)) |
| 88.48691 d | 100.3 | 2.59 | 5.727 | 16 | candidate |
| 27.75265 d | 72.02 | 1.45 | 5.71 | 50 | alias |
| 34.50716 d | 86.01 | 1.26 | 5.559 | 32 | candidate |
| 89.42015 d | 90.33 | 2.83 | 5.305 | 15 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

