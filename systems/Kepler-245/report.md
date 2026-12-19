# Kepler-245

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63004906 | 4 | 2 min | 72,902 | 2460313 to 2460559 |
| Kepler | kplr006948054 | 36 | 29 min, 59 s | 1,243,008 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 38.49 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 6 mmag (an upper bound). ZTF r: 17.99 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-245 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 162 | folded (SNR 40.7) | — | 0.02942 +0.00051 −0.00056 | 89.25 +0.46 −0.41 | 0.260 +0.128 −0.157 | 19.98 +0.57 −0.85 | 2.851 +0.031 −0.030 | 866 +30 −33 | ok, 162 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 183 transits folded at one period: T0 2455697.04682 ± 0.00243, P 7.4901696 ± 0.0000433 d, 859 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 112 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.578 +0.281 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.02690 +0.00125 −0.00121, i 89.37 +0.41 −0.45°, b 0.218 +0.148 −0.144, a/R★ 19.70 +0.69 −0.72.

**Velocities:** no velocities.

![Kepler-245 b folded, Kepler](figures/Kepler-245_b_kepler_fold.svg)

## Kepler-245 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.85) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 17.1) | — | 0.02796 +0.00102 −0.00093 | 88.65 +0.09 −0.09 | 0.814 +0.023 −0.024 | 34.64 +1.59 −1.43 | 2.417 +0.071 −0.078 | 782 +58 −51 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 80 transits folded at one period: T0 2455686.15961 ± 0.002, P 17.4609573 ± 0.0000827 d, 603 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 49 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.578 +0.281 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.02837 +0.00179 −0.00170, i 88.66 +0.08 −0.09°, b 0.813 +0.031 −0.032, a/R★ 34.64 +1.21 −1.27.

**Velocities:** no velocities.

![Kepler-245 c folded, Kepler](figures/Kepler-245_c_kepler_fold.svg)

## Kepler-245 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.68) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | 32 | 11.1 | 0.03718 +0.00069 −0.00071 | 89.58 +0.16 −0.12 | 0.413 +0.093 −0.137 | 56.40 +2.96 −2.66 | 4.669 +0.069 −0.063 | 1383 +52 −52 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.68; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**All missions on one line:** 32 times over 3.8 yr; T0 2455759.810265 ± 0.006310, P 36.27511312 ± 5.3e-4 d; χ²ᵣ 26.34, scatter 75.86 min (median error 11.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -85980 ± 86900 ms/yr (ΔBIC -22.3).

![O − C of Kepler-245 d](figures/Kepler-245_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.578 +0.281 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.03695 +0.00092 −0.00098, i 89.69 +0.18 −0.14°, b 0.306 +0.116 −0.176, a/R★ 56.39 +1.97 −2.07.

**Velocities:** no velocities.

![Kepler-245 d folded, Kepler](figures/Kepler-245_d_kepler_fold.svg)

## Kepler-245 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 378 | folded (SNR 15.9) | — | 0.01572 +0.00090 −0.00092 | 88.72 +0.81 −0.91 | 0.250 +0.168 −0.155 | 11.17 +0.42 −0.43 | 2.144 +0.093 −0.101 | 247 +29 −28 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 426 transits folded at one period: T0 2455693.68404 ± 0.00178, P 3.2198211 ± 0.0000136 d, 247 ppm in the fold.

Kepler fit: 127 of 379 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.578 +0.281 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.01886 +0.00346 −0.00357, i 86.74 +1.93 −1.05°, b 0.645 +0.197 −0.382, a/R★ 11.22 +0.39 −0.41.

**Velocities:** no velocities.

![Kepler-245 e folded, Kepler](figures/Kepler-245_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-245 b, Kepler-245 c, Kepler-245 d, Kepler-245 e subtracted; 72,519 points over 246.344 d, white noise 40390 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.576425 d | 6149 | 1.68 | 5.244 | 30 | residue |
| 1.684767 d | 8566 | 0.424 | 5.199 | 61 | unstable |
| 0.847342 d | 5923 | 0.393 | 4.914 | 121 | candidate |
| 1.373556 d | 5833 | 0.643 | 4.877 | 75 | unstable |
| 0.6867278 d | 4722 | 0.474 | 4.802 | 151 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-245 b, Kepler-245 c, Kepler-245 d, Kepler-245 e subtracted; 1,239,613 points over 1459.46 d, white noise 2333 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5667868 d | 65.97 | 2.31 | 10.34 | 2159 | threshold (inconsistent depths: χ²/dof 1.8) |
| 97.38172 d | 392.1 | 7.6 | 9.614 | 13 | threshold (one transit deviates (epoch 9, 5.5σ; another planet's transit or a gap's edge?)) |
| 19.31118 d | 203.7 | 5.18 | 8.45 | 64 | unstable (inconsistent depths: χ²/dof 2.8) |
| 1.133566 d | 68.24 | 2.31 | 7.565 | 1080 | alias (inconsistent depths: χ²/dof 1.8) |
| 9.656578 d | 206.6 | 2.09 | 7.421 | 124 | residue (inconsistent depths: χ²/dof 2.3; odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (110 and 305 ppm): an eclipsing binary at 19.3132 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-245 b, Kepler-245 c, Kepler-245 d, Kepler-245 e subtracted; 1,312,425 points over 5594.69 d, white noise 2438 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5667857 d | 68.68 | 2.17 | 10.7 | 2341 | threshold (inconsistent depths: χ²/dof 1.8) |
| 97.38606 d | 407 | 7 | 9.645 | 15 | threshold (one transit deviates (epoch 9, 6.4σ; another planet's transit or a gap's edge?)) |
| 19.31296 d | 189.8 | 5.78 | 8.699 | 70 | unstable (inconsistent depths: χ²/dof 3.2) |
| 38.5472 d | 246.3 | 5.7 | 7.951 | 35 | unstable (inconsistent depths: χ²/dof 5.1) |
| 59.91354 d | 228.9 | 9.36 | 7.903 | 20 | threshold (inconsistent depths: χ²/dof 7.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

