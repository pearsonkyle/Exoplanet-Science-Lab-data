# Kepler-102

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123357864 | 12 | 2 min | 200,182 | 2458683 to 2460559 |
| Kepler | kplr010187017 | 46 | 29 min, 59 s | 1,829,222 | 2454954 to 2456424 |

## Kepler-102 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 1.7) | — | — | — | — | — | — | — | not run |
| Kepler | 240 | folded (SNR 13.1) | — | 0.00702 +0.00111 −0.00111 | 87.46 +1.91 −0.38 | 0.730 +0.096 −0.551 | 16.37 +0.43 −0.40 | 1.708 +0.723 −0.273 | 49 +17 −14 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 258 transits folded at one period: T0 2455687.87829 ± 0.00198, P 5.2869225 ± 0.0000246 d, 43.1 ppm in the fold.

Kepler fit: 79 of 236 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-102 b folded, Kepler](figures/Kepler-102_b_kepler_fold.svg)

## Kepler-102 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 183 | folded (SNR 16.6) | — | 0.00841 +0.00031 −0.00033 | 89.71 +0.21 −0.30 | 0.098 +0.098 −0.072 | 19.28 +0.43 −0.40 | 2.802 +0.060 −0.065 | 71 +5 −5 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 194 transits folded at one period: T0 2455687.19272 ± 0.00251, P 7.0713361 ± 0.0000419 d, 51.4 ppm in the fold.

Kepler fit: 61 of 183 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-102 c folded, Kepler](figures/Kepler-102_c_kepler_fold.svg)

## Kepler-102 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 6.24) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | 102 | 6.14 | 0.01493 +0.00020 −0.00020 | 89.64 +0.24 −0.26 | 0.161 +0.110 −0.107 | 25.59 +0.34 −0.56 | 3.080 +0.021 −0.021 | 223 +6 −6 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.24; 7.1 and above the same search at other phases are needed).

Kepler fit: 51 of 102 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 102 times over 4.0 yr; T0 2455678.590978 ± 0.000620, P 10.31174147 ± 1.7e-5 d; χ²ᵣ 2.642, scatter 16.96 min (median error 6.14 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3375 ± 3020 ms/yr (ΔBIC 1.331).

![O − C of Kepler-102 d](figures/Kepler-102_d_oc.svg)

![Kepler-102 d folded, Kepler](figures/Kepler-102_d_kepler_fold.svg)

## Kepler-102 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 12.3) | — | 0.02551 +0.00106 −0.00101 | 89.63 +0.24 −0.24 | 0.223 +0.140 −0.145 | 34.49 +0.78 −0.76 | 3.567 +0.077 −0.113 | 651 +55 −50 | ok, 16 windows |
| Kepler | 80 | 80 | 1.54 | 0.02754 +0.00020 −0.00015 | 89.68 +0.20 −0.15 | 0.190 +0.086 −0.121 | 34.66 +0.52 −0.74 | 3.595 +0.009 −0.008 | 758 +11 −8 | ok, 80 windows |

TESS: too shallow to time transit by transit; all 25 transits folded at one period: T0 2459617.70899 ± 0.00315, P 16.1456243 ± 0.000094 d, 605 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 80 windows (the model integrates over the longer exposure).

**All missions on one line:** 80 times over 3.8 yr; T0 2455662.018743 ± 0.000183, P 16.14567819 ± 7.4e-6 d; χ²ᵣ 2.589, scatter 7.765 min (median error 1.54 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -303 ± 1400 ms/yr (ΔBIC 4.261).

![O − C of Kepler-102 e](figures/Kepler-102_e_oc.svg)

![Kepler-102 e folded, TESS](figures/Kepler-102_e_tess_fold.svg)

![Kepler-102 e folded, Kepler](figures/Kepler-102_e_kepler_fold.svg)

## Kepler-102 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.09) | — | — | — | — | — | — | — | not run |
| Kepler | 46 | folded (SNR 20) | — | 0.01174 +0.00035 −0.00035 | 89.29 +0.07 −0.06 | 0.615 +0.039 −0.050 | 49.31 +1.32 −1.32 | 3.410 +0.131 −0.097 | 138 +8 −8 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455691.81989 ± 0.00292, P 27.4530646 ± 0.000189 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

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

