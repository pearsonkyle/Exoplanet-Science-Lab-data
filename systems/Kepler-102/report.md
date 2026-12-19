# Kepler-102

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123357864 | 12 | 2 min | 200,182 | 2458683 to 2460559 |
| Kepler | kplr010187017 | 46 | 29 min, 59 s | 1,829,222 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 12 sectors; 5-95 % range 1.93 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-102 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 1.7) | — | — | — | — | — | — | — | not run |
| Kepler | 240 | folded (SNR 13.1) | — | 0.00682 +0.00120 −0.00105 | 87.48 +1.93 −0.45 | 0.718 +0.108 −0.557 | 16.01 +0.53 −0.48 | 1.763 +0.729 −0.310 | 47 +18 −13 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 258 transits folded at one period: T0 2455687.87829 ± 0.00198, P 5.2869225 ± 0.0000246 d, 43.1 ppm in the fold.

Kepler fit: 79 of 236 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.463 +0.177 −0.133 g/cm³, every a/R★ from it): Rp/R★ 0.01075 +0.00114 −0.00108, i 88.71 +0.74 −0.63°, b 0.345 +0.167 −0.200, a/R★ 15.38 +0.36 −0.28.

**Transits and velocities in one fit** (124 velocities: HIRES · Weiss 2024, 71; HARPN HARPN · DRS 3.3.12, 53; left out as too coarse for this planet: HARPN HARPN · DRS 0.3.7, Gaia RVS): the amplitude is not measured: K < 2.122 m/s, mass < 0.008996 M Jup (95%), e 0.624 +0.227 −0.339 (consistent with zero: under 0.911 at 95%). The catalogue: K 0.47 m/s, 0.00346099 M Jup, e 0.1. Also fitted as velocity signals: Kepler-102 e (K 1.0 m/s), Kepler-102 f (K 0.1 m/s), Kepler-102 d (K 1.2 m/s), Kepler-102 c (K 0.4 m/s).

![Kepler-102 b folded, Kepler](figures/Kepler-102_b_kepler_fold.svg)

## Kepler-102 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 183 | folded (SNR 16.6) | — | 0.00837 +0.00031 −0.00031 | 89.67 +0.23 −0.34 | 0.110 +0.112 −0.075 | 18.82 +0.44 −0.46 | 2.862 +0.075 −0.070 | 70 +5 −5 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 194 transits folded at one period: T0 2455687.19272 ± 0.00251, P 7.0713361 ± 0.0000419 d, 51.4 ppm in the fold.

Kepler fit: 61 of 183 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.463 +0.177 −0.133 g/cm³, every a/R★ from it): Rp/R★ 0.00754 +0.00215 −0.00148, i 87.32 +1.03 −2.57°, b 0.874 +0.829 −0.332, a/R★ 18.67 +0.44 −0.34.

**Transits and velocities in one fit** (126 velocities: HIRES · Weiss 2024, 73; HARPN HARPN · DRS 3.3.12, 53; left out as too coarse for this planet: HARPN HARPN · DRS 0.3.7, Gaia RVS): the amplitude is not measured: K < 1.573 m/s, mass < 0.00889 M Jup (95%), e 0.444 +0.412 −0.307 (consistent with zero: under 0.936 at 95%). The catalogue: K 0.66 m/s, 0.0053488 M Jup, e 0.094. Also fitted as velocity signals: Kepler-102 e (K 1.0 m/s), Kepler-102 f (K 0.1 m/s), Kepler-102 d (K 1.0 m/s), Kepler-102 b (K 0.2 m/s).

![Kepler-102 c folded, Kepler](figures/Kepler-102_c_kepler_fold.svg)

## Kepler-102 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 6.24) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | 102 | 6.14 | 0.01498 +0.00021 −0.00019 | 89.47 +0.32 −0.28 | 0.236 +0.113 −0.141 | 25.23 +0.59 −0.87 | 3.083 +0.021 −0.022 | 224 +6 −6 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.24; 7.1 and above the same search at other phases are needed).

Kepler fit: 51 of 102 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 102 times over 4.0 yr; T0 2455678.590978 ± 0.000620, P 10.31174147 ± 1.7e-5 d; χ²ᵣ 2.642, scatter 16.96 min (median error 6.14 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3375 ± 3020 ms/yr (ΔBIC 1.331).

![O − C of Kepler-102 d](figures/Kepler-102_d_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.463 +0.177 −0.133 g/cm³, every a/R★ from it): Rp/R★ 0.01560 +0.00051 −0.00051, i 89.13 +0.33 −0.23°, b 0.364 +0.095 −0.136, a/R★ 24.01 +0.56 −0.44.

**Transits and velocities in one fit** (125 velocities: HIRES · Weiss 2024, 71; HARPN HARPN · DRS 3.3.12, 54; left out as too coarse for this planet: HARPN HARPN · DRS 0.3.7, Gaia RVS): the amplitude is not measured: K < 1.654 m/s, mass < 0.01527 M Jup (95%), e 0.079 +0.122 −0.055 (consistent with zero: under 0.314 at 95%). The catalogue: K 1.02 m/s, 0.00943906 M Jup, e 0.092. Also fitted as velocity signals: Kepler-102 e (K 0.9 m/s), Kepler-102 f (K 0.2 m/s), Kepler-102 c (K 0.3 m/s), Kepler-102 b (K 0.2 m/s).

![Kepler-102 d folded, Kepler](figures/Kepler-102_d_kepler_fold.svg)

## Kepler-102 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 12.3) | — | 0.02554 +0.00112 −0.00099 | 89.54 +0.27 −0.27 | 0.275 +0.143 −0.158 | 33.88 +0.99 −1.02 | 3.583 +0.096 −0.125 | 652 +58 −50 | ok, 16 windows |
| Kepler | 80 | 80 | 1.54 | 0.02769 +0.00029 −0.00023 | 89.55 +0.23 −0.17 | 0.269 +0.093 −0.132 | 34.01 +0.95 −1.05 | 3.599 +0.010 −0.009 | 767 +16 −13 | ok, 80 windows |

TESS: too shallow to time transit by transit; all 25 transits folded at one period: T0 2459617.70899 ± 0.00315, P 16.1456243 ± 0.000094 d, 605 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 80 windows (the model integrates over the longer exposure).

**All missions on one line:** 80 times over 3.8 yr; T0 2455662.018743 ± 0.000183, P 16.14567819 ± 7.4e-6 d; χ²ᵣ 2.589, scatter 7.765 min (median error 1.54 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -303 ± 1400 ms/yr (ΔBIC 4.261).

![O − C of Kepler-102 e](figures/Kepler-102_e_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.463 +0.177 −0.133 g/cm³, every a/R★ from it): Rp/R★ 0.02833 +0.00032 −0.00031, i 89.27 +0.11 −0.08°, b 0.410 +0.037 −0.054, a/R★ 32.38 +0.76 −0.60.

**Transits and velocities in one fit** (126 velocities: HIRES · Weiss 2024, 72; HARPN HARPN · DRS 3.3.12, 54; left out as too coarse for this planet: HARPN HARPN · DRS 0.3.7, Gaia RVS): the amplitude is not measured: K < 1.629 m/s, mass < 0.01702 M Jup (95%), e 0.078 +0.112 −0.054 (consistent with zero: under 0.347 at 95%). The catalogue: K 1.37 m/s, 0.01478785 M Jup, e 0.089. Also fitted as velocity signals: Kepler-102 f (K 0.2 m/s), Kepler-102 d (K 0.9 m/s), Kepler-102 c (K 0.4 m/s), Kepler-102 b (K 0.2 m/s).

![Kepler-102 e folded, TESS](figures/Kepler-102_e_tess_fold.svg)

![Kepler-102 e folded, Kepler](figures/Kepler-102_e_kepler_fold.svg)

## Kepler-102 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.09) | — | — | — | — | — | — | — | not run |
| Kepler | 46 | folded (SNR 20) | — | 0.01185 +0.00033 −0.00035 | 89.24 +0.08 −0.06 | 0.641 +0.037 −0.050 | 48.01 +1.71 −1.54 | 3.421 +0.124 −0.103 | 141 +8 −8 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455691.81989 ± 0.00292, P 27.4530646 ± 0.000189 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.463 +0.177 −0.133 g/cm³, every a/R★ from it): Rp/R★ 0.01512 +0.00011 −0.00020, i 89.90 +0.07 −0.10°, b 0.084 +0.081 −0.056, a/R★ 46.13 +1.08 −0.85.

**Transits and velocities in one fit** (126 velocities: HIRES · Weiss 2024, 73; HARPN HARPN · DRS 3.3.12, 53; left out as too coarse for this planet: HARPN HARPN · DRS 0.3.7, Gaia RVS): the amplitude is not measured: K < 4.237 m/s, mass < 0.02677 M Jup (95%), e 0.805 +0.083 −0.144, ω 200.7 +315.5 −12.3°. The catalogue: K 1.1 m/s, 0.01352931 M Jup, e 0.1. Also fitted as velocity signals: Kepler-102 e (K 0.9 m/s), Kepler-102 d (K 0.8 m/s), Kepler-102 c (K 0.3 m/s), Kepler-102 b (K 0.2 m/s).

![Kepler-102 f folded, Kepler](figures/Kepler-102_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-102 b, Kepler-102 c, Kepler-102 d, Kepler-102 e, Kepler-102 f subtracted; 199,309 points over 1875.85 d, white noise 1716 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.197 d | 1796 | 3 | 11.67 | 2 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 11, -3.4σ; another planet's transit or a gap's edge?)) |
| 94.40339 d | 1538 | 3.61 | 10.94 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (2296 and 692 ppm): an eclipsing binary at 188.8068 d?) |
| 95.68111 d | 1222 | 4.65 | 10.66 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 18, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (548 and 2000 ppm): an eclipsing binary at 191.3622 d?) |
| 99.55935 d | 1185 | 3.32 | 10.21 | 3 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 18, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (605 and 2386 ppm): an eclipsing binary at 199.1187 d?) |
| 85.54246 d | 934.8 | 3.92 | 10.06 | 4 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 21, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (1311 and 547 ppm): an eclipsing binary at 171.0849 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-102 b, Kepler-102 c, Kepler-102 d, Kepler-102 e, Kepler-102 f subtracted; 1,823,212 points over 1470.43 d, white noise 281.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.5772 d | 200.7 | 1.51 | 14.96 | 18 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 51.6; odd/even depths differ by 10.8σ; odd/even depths differ by 10.7σ (59 and 345 ppm): an eclipsing binary at 157.1544 d?; secondary eclipse at phase 0.107, 87% of the transit's depth (SNR 12.2): a companion that bright is a star (eclipsing binary)) |
| 69.44561 d | 184.8 | 1.72 | 14.54 | 19 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 50.0; odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (123 and 256 ppm): an eclipsing binary at 138.8912 d?; secondary eclipse at phase 0.154, 56% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 78.13474 d | 165 | 2.19 | 13.77 | 16 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 57.1; odd/even depths differ by 11.7σ; odd/even depths differ by 11.7σ (26 and 306 ppm): an eclipsing binary at 156.2695 d?) |
| 6.222156 d | 41.24 | 2.05 | 11.86 | 205 | candidate (inconsistent depths: χ²/dof 6.0) |
| 4.962896 d | 52.28 | 0.95 | 11.79 | 249 | candidate (inconsistent depths: χ²/dof 6.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-102 b, Kepler-102 c, Kepler-102 d, Kepler-102 e, Kepler-102 f subtracted; 2,023,368 points over 5605.67 d, white noise 285.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.57728 d | 195.5 | 1.51 | 16.76 | 20 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 59.6; odd/even depths differ by 12.0σ; odd/even depths differ by 11.9σ (59 and 336 ppm): an eclipsing binary at 157.1546 d?; secondary eclipse at phase 0.107, 90% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |
| 69.46881 d | 164.1 | 2.11 | 16.59 | 24 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 46.4; odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (87 and 244 ppm): an eclipsing binary at 138.9376 d?; secondary eclipse at phase 0.912, 55% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |
| 82.76188 d | 173.2 | 2.42 | 16.32 | 20 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 51.4; odd/even depths differ by 13.4σ; odd/even depths differ by 13.5σ (300 and 10 ppm): an eclipsing binary at 165.5238 d?; secondary eclipse at phase 0.960, 45% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 81.79363 d | 172.7 | 2.05 | 15.53 | 18 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 64.3; odd/even depths differ by 13.9σ; odd/even depths differ by 13.7σ (338 and 33 ppm): an eclipsing binary at 163.5873 d?; secondary eclipse at phase 0.433, 51% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 62.12627 d | 74.06 | 7.47 | 15.38 | 22 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 53.8; odd/even depths differ by 8.6σ; odd/even depths differ by 8.2σ (34 and 114 ppm): an eclipsing binary at 124.2525 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

