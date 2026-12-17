# Kepler-245

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63004906 | 4 | 2 min | 72,902 | 2460313 to 2460559 |
| Kepler | kplr006948054 | 36 | 29 min, 59 s | 1,243,008 | 2454965 to 2456424 |

## Kepler-245 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 162 | folded (SNR 40.2) | — | 0.02852 +0.00067 −0.00067 | 89.26 +0.48 −0.41 | 0.256 +0.128 −0.164 | 19.88 +0.56 −0.79 | 2.867 +0.039 −0.043 | 814 +38 −38 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 178 transits folded at one period: T0 2455697.04682 ± 0.00243, P 7.4901696 ± 0.0000433 d, 857 ppm in the fold.

Kepler fit: 81 of 162 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-245 b folded, Kepler](figures/Kepler-245_b_kepler_fold.svg)

## Kepler-245 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.84) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 16.6) | — | 0.02778 +0.00099 −0.00105 | 88.66 +0.10 −0.09 | 0.809 +0.024 −0.026 | 34.70 +1.65 −1.55 | 2.442 +0.073 −0.079 | 772 +56 −57 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455686.15961 ± 0.002, P 17.4609573 ± 0.0000827 d, 596 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-245 c folded, Kepler](figures/Kepler-245_c_kepler_fold.svg)

## Kepler-245 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.67) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | 32 | 11.1 | 0.03718 +0.00069 −0.00071 | 89.58 +0.16 −0.12 | 0.413 +0.093 −0.137 | 56.40 +2.96 −2.66 | 4.669 +0.069 −0.063 | 1383 +52 −52 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.67; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**All missions on one line:** 32 times over 3.8 yr; T0 2455759.810265 ± 0.006310, P 36.27511312 ± 5.3e-4 d; χ²ᵣ 26.34, scatter 75.86 min (median error 11.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -85980 ± 86900 ms/yr (ΔBIC -22.3).

![O − C of Kepler-245 d](figures/Kepler-245_d_oc.svg)

**Velocities:** no velocities.

![Kepler-245 d folded, Kepler](figures/Kepler-245_d_kepler_fold.svg)

## Kepler-245 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 378 | folded (SNR 15.8) | — | 0.01596 +0.00087 −0.00088 | 88.64 +0.89 −0.84 | 0.266 +0.160 −0.171 | 11.17 +0.44 −0.46 | 2.145 +0.092 −0.096 | 255 +28 −27 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 409 transits folded at one period: T0 2455693.68541 ± 0.00174, P 3.2198241 ± 0.0000133 d, 249 ppm in the fold.

Kepler fit: 99 of 296 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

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

