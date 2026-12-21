# Kepler-150

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121598758 | 2 | 2 min | 33,134 | 2460480 to 2460533 |
| Kepler | kplr005351250 | 29 | 29 min, 59 s | 936,086 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 26.75 ppt. ZTF r: no period in 1 seasons, rms beyond its errors 8.623 mmag (an upper bound).

## Kepler-150 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.02) | — | — | — | — | — | — | — | not run |
| Kepler | 325 | folded (SNR 15.1) | — | 0.01318 +0.00097 −0.00077 | 88.21 +1.20 −1.17 | 0.332 +0.207 −0.221 | 10.57 +0.44 −0.39 | 2.350 +0.159 −0.211 | 174 +26 −20 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 350 transits folded at one period: T0 2455695.54686 ± 0.00226, P 3.4280417 ± 0.0000184 d, 162 ppm in the fold.

Kepler fit: 109 of 325 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.948 +0.131 −0.188 g/cm³, every a/R★ from it): Rp/R★ 0.01475 +0.00239 −0.00280, i 87.62 +1.55 −1.31°, b 0.440 +0.243 −0.286, a/R★ 10.66 +0.23 −0.35.

**Velocities:** no velocities.

![Kepler-150 b folded, Kepler](figures/Kepler-150_b_kepler_fold.svg)

## Kepler-150 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | 141 | 6.38 | 0.03423 +0.00050 −0.00041 | 89.08 +0.49 −0.38 | 0.287 +0.103 −0.148 | 17.79 +0.60 −0.63 | 3.144 +0.027 −0.022 | 1172 +35 −28 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 79 windows (the model integrates over the longer exposure).

**All missions on one line:** 141 times over 4.0 yr; T0 2455707.361154 ± 0.000373, P 7.38198703 ± 7.1e-6 d; χ²ᵣ 1.237, scatter 7.798 min (median error 6.38 min). No flag.

No period stands out in the O − C.

Period change (not significant): -363.9 ± 1090 ms/yr (ΔBIC 4.81).

![O − C of Kepler-150 c](figures/Kepler-150_c_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.948 +0.131 −0.188 g/cm³, every a/R★ from it): Rp/R★ 0.03333 +0.00072 −0.00070, i 89.32 +0.42 −0.43°, b 0.212 +0.123 −0.129, a/R★ 17.77 +0.39 −0.59.

**Velocities:** no velocities.

![Kepler-150 c folded, Kepler](figures/Kepler-150_c_kepler_fold.svg)

## Kepler-150 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 37.7) | — | 0.02622 +0.00042 −0.00047 | 89.48 +0.33 −0.32 | 0.232 +0.127 −0.146 | 25.37 +0.63 −0.95 | 3.776 +0.037 −0.034 | 687 +22 −25 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 99 transits folded at one period: T0 2455690.64952 ± 0.00327, P 12.5609481 ± 0.0000974 d, 685 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 49 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.948 +0.131 −0.188 g/cm³, every a/R★ from it): Rp/R★ 0.02584 +0.00095 −0.00099, i 89.53 +0.31 −0.33°, b 0.207 +0.136 −0.137, a/R★ 25.33 +0.56 −0.84.

**Velocities:** no velocities.

![Kepler-150 d folded, Kepler](figures/Kepler-150_d_kepler_fold.svg)

## Kepler-150 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 22.7) | — | 0.02306 +0.00064 −0.00065 | 89.50 +0.17 −0.14 | 0.409 +0.092 −0.129 | 46.31 +2.07 −2.02 | 4.759 +0.094 −0.098 | 532 +30 −30 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455695.02312 ± 0.00437, P 30.8256881 ± 0.00032 d, 524 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 21 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.948 +0.131 −0.188 g/cm³, every a/R★ from it): Rp/R★ 0.02471 +0.00128 −0.00124, i 89.32 +0.15 −0.12°, b 0.550 +0.088 −0.115, a/R★ 46.08 +1.01 −1.53.

**Velocities:** no velocities.

![Kepler-150 e folded, Kepler](figures/Kepler-150_e_kepler_fold.svg)

## Kepler-150 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 28 | 0.03626 +0.00131 −0.00121 | 89.96 +0.03 −0.03 | 0.248 +0.161 −0.170 | 343.23 +13.93 −15.73 | 14.046 +0.752 −0.487 | 1315 +97 −86 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.948 +0.131 −0.188 g/cm³, every a/R★ from it): Rp/R★ 0.03587 +0.00106 −0.00119, i 89.97 +0.02 −0.02°, b 0.192 +0.133 −0.129, a/R★ 347.09 +7.63 −11.53.

**Velocities:** no velocities.

![Kepler-150 f folded, Kepler](figures/Kepler-150_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-150 b, Kepler-150 c, Kepler-150 d, Kepler-150 e, Kepler-150 f subtracted; 32,926 points over 53.2489 d, white noise 27010 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.564897 d | 10210 | 0.781 | 5.72 | 12 | unstable |
| 2.363003 d | 10870 | 0.443 | 5.378 | 17 | candidate |
| 18.5043 d | 11720 | 2.11 | 5.364 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 7.086216 d | 10910 | 1.2 | 5.351 | 6 | unstable (single event: one transit carries 68% of the SNR²) |
| 18.86957 d | 15020 | 1.25 | 5.311 | 3 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-150 b, Kepler-150 c, Kepler-150 d, Kepler-150 e, Kepler-150 f subtracted; 933,632 points over 1459.45 d, white noise 1565 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.53475 d | 225 | 9.62 | 9.038 | 15 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 15.7) |
| 93.80423 d | 482.8 | 3.09 | 8.817 | 11 | threshold |
| 90.76561 d | 270.8 | 7.78 | 8.772 | 12 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 9, 10.5σ; another planet's transit or a gap's edge?)) |
| 61.16262 d | 192.1 | 8.05 | 8.331 | 20 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 14.1; odd/even depths differ by 5.0σ; odd/even depths differ by 5.2σ (72 and 312 ppm): an eclipsing binary at 122.3252 d?) |
| 44.94988 d | 242.9 | 4.84 | 8.301 | 24 | threshold (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 19, 9.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-150 b, Kepler-150 c, Kepler-150 d, Kepler-150 e, Kepler-150 f subtracted; 966,987 points over 5568.63 d, white noise 1575 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.53122 d | 225.3 | 9.65 | 9.143 | 15 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 15.5) |
| 90.75946 d | 271.6 | 7.78 | 8.875 | 12 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 9, 11.1σ; another planet's transit or a gap's edge?)) |
| 44.94869 d | 242.4 | 4.85 | 8.472 | 25 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 19, 10.0σ; another planet's transit or a gap's edge?)) |
| 51.81559 d | 224.9 | 5.48 | 8.002 | 22 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 16, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.2σ (128 and 312 ppm): an eclipsing binary at 103.6312 d?) |
| 93.63938 d | 243.9 | 8.54 | 7.974 | 11 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 19.0; odd/even depths differ by 5.6σ; odd/even depths differ by 5.4σ (380 and 44 ppm): an eclipsing binary at 187.2788 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

