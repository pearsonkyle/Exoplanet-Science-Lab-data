# Kepler-33

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158935283 | 5 | 2 min | 80,173 | 2460313 to 2460559 |
| Kepler | kplr009458613 | 37 | 29 min, 59 s | 1,289,823 | 2454965 to 2456424 |

## Kepler-33 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 16.2) | — | 0.00822 +0.00056 −0.00054 | 88.60 +0.95 −1.06 | 0.214 +0.159 −0.147 | 8.76 +0.36 −0.36 | 4.827 +0.234 −0.224 | 68 +9 −9 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 241 transits folded at one period: T0 2455696.07984 ± 0.00445, P 5.6681335 ± 0.0000598 d, 67.8 ppm in the fold.

Kepler fit: 56 of 224 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-33 b folded, Kepler](figures/Kepler-33_b_kepler_fold.svg)

## Kepler-33 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 37.7) | — | 0.01516 +0.00035 −0.00034 | 89.41 +0.41 −0.57 | 0.157 +0.143 −0.108 | 15.21 +0.29 −0.45 | 6.619 +0.089 −0.099 | 230 +11 −10 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455688.16109 ± 0.00582, P 13.1756058 ± 0.000182 d, 217 ppm in the fold.

Kepler fit: 33 of 97 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-33 c folded, Kepler](figures/Kepler-33_c_kepler_fold.svg)

## Kepler-33 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |
| Kepler | 59 | 59 | 7.73 | 0.02571 +0.00024 −0.00020 | 89.61 +0.27 −0.37 | 0.143 +0.129 −0.098 | 21.14 +0.23 −0.57 | 7.988 +0.040 −0.035 | 661 +12 −10 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 41 windows (the model integrates over the longer exposure).

**All missions on one line:** 59 times over 3.9 yr; T0 2455784.787198 ± 0.000768, P 21.77569824 ± 4.3e-5 d; χ²ᵣ 1.517, scatter 9.406 min (median error 7.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): -9513 ± 7250 ms/yr (ΔBIC 1.462).

![O − C of Kepler-33 d](figures/Kepler-33_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-33 d folded, Kepler](figures/Kepler-33_d_kepler_fold.svg)

## Kepler-33 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | 40 | 16.4 | 0.01923 +0.00029 −0.00031 | 89.64 +0.25 −0.30 | 0.172 +0.135 −0.118 | 27.49 +0.53 −0.80 | 8.846 +0.119 −0.112 | 370 +11 −12 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 3.9 yr; T0 2455763.489409 ± 0.002480, P 31.78499732 ± 2.0e-4 d; χ²ᵣ 1.987, scatter 32.29 min (median error 16.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 38480 ± 32600 ms/yr (ΔBIC 0.9151).

![O − C of Kepler-33 e](figures/Kepler-33_e_oc.svg)

**Velocities:** no useful velocities.

![Kepler-33 e folded, Kepler](figures/Kepler-33_e_kepler_fold.svg)

## Kepler-33 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 32 | 14.2 | 0.02123 +0.00024 −0.00024 | 89.75 +0.17 −0.23 | 0.142 +0.124 −0.095 | 32.25 +0.38 −0.85 | 9.814 +0.081 −0.063 | 451 +10 −10 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 22 windows (the model integrates over the longer exposure).

**All missions on one line:** 32 times over 3.9 yr; T0 2455785.112189 ± 0.002320, P 41.02788130 ± 2.5e-4 d; χ²ᵣ 2.456, scatter 22.19 min (median error 14.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -22290 ± 39300 ms/yr (ΔBIC 2.675).

![O − C of Kepler-33 f](figures/Kepler-33_f_oc.svg)

**Velocities:** no useful velocities.

![Kepler-33 f folded, Kepler](figures/Kepler-33_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-33 b, Kepler-33 c, Kepler-33 d, Kepler-33 e, Kepler-33 f subtracted; 79,691 points over 246.344 d, white noise 9491 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.90667 d | 4204 | 10.8 | 8.071 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 52.94585 d | 5369 | 6 | 6.441 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 13.94553 d | 1498 | 7.16 | 6.066 | 10 | candidate (one transit deviates (epoch 0, 4.7σ; another planet's transit or a gap's edge?)) |
| 26.57483 d | 2437 | 6.57 | 6.022 | 4 | alias |
| 26.8895 d | 2468 | 5.52 | 5.861 | 5 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-33 b, Kepler-33 c, Kepler-33 d, Kepler-33 e, Kepler-33 f subtracted; 1,286,307 points over 1459.46 d, white noise 887.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.83772 d | 64.45 | 5.09 | 6.974 | 47 | candidate |
| 83.88264 d | 91.8 | 6.64 | 6.285 | 14 | candidate |
| 91.76615 d | 115.4 | 3.72 | 6.029 | 15 | candidate |
| 22.863 d | 37.63 | 8.62 | 5.912 | 55 | alias |
| 14.0948 d | 43.34 | 3.98 | 5.649 | 91 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

