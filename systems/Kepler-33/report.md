# Kepler-33

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158935283 | 5 | 2 min | 80,173 | 2460313 to 2460559 |
| Kepler | kplr009458613 | 37 | 29 min, 59 s | 1,289,823 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 8.695 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-33 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 16) | — | 0.00825 +0.00055 −0.00053 | 88.59 +0.93 −1.14 | 0.219 +0.165 −0.145 | 8.78 +0.38 −0.34 | 4.805 +0.200 −0.221 | 68 +9 −8 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455696.07984 ± 0.00445, P 5.6681459 ± 0.0000598 d, 67.9 ppm in the fold.

Kepler fit: 56 of 224 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.371 +0.014 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.00769 +0.00379 −0.00309, i 83.52 +3.73 −3.95°, b 0.967 +0.585 −0.556, a/R★ 8.58 +0.11 −0.13.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 37720 m/s, mass < 485.2 M Jup (95%), e held.

![Kepler-33 b folded, Kepler](figures/Kepler-33_b_kepler_fold.svg)

## Kepler-33 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 37.7) | — | 0.01518 +0.00038 −0.00036 | 89.38 +0.43 −0.50 | 0.166 +0.125 −0.114 | 15.21 +0.34 −0.42 | 6.600 +0.103 −0.100 | 230 +12 −11 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455688.16109 ± 0.00582, P 13.1756058 ± 0.000182 d, 217 ppm in the fold.

Kepler fit: 33 of 97 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.371 +0.014 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.01350 +0.00109 −0.00103, i 89.31 +0.49 −0.59°, b 0.181 +0.154 −0.129, a/R★ 15.05 +0.19 −0.23.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 20580 m/s, mass < 324.5 M Jup (95%), e held.

![Kepler-33 c folded, Kepler](figures/Kepler-33_c_kepler_fold.svg)

## Kepler-33 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.2) | — | — | — | — | — | — | — | not run |
| Kepler | 59 | 59 | 7.73 | 0.02571 +0.00024 −0.00020 | 89.61 +0.27 −0.37 | 0.143 +0.129 −0.098 | 21.14 +0.23 −0.57 | 7.988 +0.040 −0.035 | 661 +12 −10 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.2; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 41 windows (the model integrates over the longer exposure).

**All missions on one line:** 59 times over 3.9 yr; T0 2455784.787198 ± 0.000768, P 21.77569824 ± 4.3e-5 d; χ²ᵣ 1.517, scatter 9.406 min (median error 7.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): -9513 ± 7250 ms/yr (ΔBIC 1.462).

![O − C of Kepler-33 d](figures/Kepler-33_d_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.371 +0.014 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.02555 +0.00045 −0.00045, i 89.49 +0.30 −0.28°, b 0.186 +0.100 −0.111, a/R★ 21.04 +0.27 −0.32.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 9024 m/s, mass < 158.1 M Jup (95%), e held.

![Kepler-33 d folded, Kepler](figures/Kepler-33_d_kepler_fold.svg)

## Kepler-33 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | 40 | 16.4 | 0.01923 +0.00029 −0.00031 | 89.64 +0.25 −0.30 | 0.172 +0.135 −0.118 | 27.49 +0.53 −0.80 | 8.846 +0.119 −0.112 | 370 +11 −12 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 3.9 yr; T0 2455763.489409 ± 0.002480, P 31.78499732 ± 2.0e-4 d; χ²ᵣ 1.987, scatter 32.29 min (median error 16.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 38480 ± 32600 ms/yr (ΔBIC 0.9151).

![O − C of Kepler-33 e](figures/Kepler-33_e_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.371 +0.014 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.01895 +0.00048 −0.00046, i 89.56 +0.27 −0.25°, b 0.212 +0.112 −0.128, a/R★ 27.07 +0.35 −0.41.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 15460 m/s, mass < 324.1 M Jup (95%), e held.

![Kepler-33 e folded, Kepler](figures/Kepler-33_e_kepler_fold.svg)

## Kepler-33 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 32 | 14.2 | 0.02123 +0.00024 −0.00024 | 89.75 +0.17 −0.23 | 0.142 +0.124 −0.095 | 32.25 +0.38 −0.85 | 9.814 +0.081 −0.063 | 451 +10 −10 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 22 windows (the model integrates over the longer exposure).

**All missions on one line:** 32 times over 3.9 yr; T0 2455785.112189 ± 0.002320, P 41.02788130 ± 2.5e-4 d; χ²ᵣ 2.456, scatter 22.19 min (median error 14.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -22290 ± 39300 ms/yr (ΔBIC 2.675).

![O − C of Kepler-33 f](figures/Kepler-33_f_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.371 +0.014 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.02186 +0.00043 −0.00042, i 89.78 +0.14 −0.20°, b 0.122 +0.108 −0.080, a/R★ 32.09 +0.41 −0.49.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 13270 m/s, mass < 293.7 M Jup (95%), e held.

![Kepler-33 f folded, Kepler](figures/Kepler-33_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-33 b, Kepler-33 c, Kepler-33 d, Kepler-33 e, Kepler-33 f subtracted; 79,709 points over 246.346 d, white noise 9486 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.90667 d | 4205 | 10.8 | 8.078 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 26.88638 d | 2168 | 7.08 | 6.159 | 5 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?)) |
| 13.94808 d | 1464 | 7.3 | 6.119 | 10 | candidate (one transit deviates (epoch 1, 4.2σ; another planet's transit or a gap's edge?)) |
| 69.7591 d | 5263 | 2.78 | 6.073 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 26.5751 d | 2437 | 6.57 | 6.065 | 4 | alias |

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

**TESS + Kepler:** Kepler-33 b, Kepler-33 c, Kepler-33 d, Kepler-33 e, Kepler-33 f subtracted; 1,366,707 points over 5594.69 d, white noise 929.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.83788 d | 65.52 | 4.88 | 6.954 | 52 | alias |
| 83.88273 d | 85.45 | 7.91 | 6.456 | 15 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 10, 4.7σ; another planet's transit or a gap's edge?)) |
| 14.09489 d | 43.05 | 3.98 | 5.627 | 101 | alias |
| 51.67603 d | 53.24 | 8.18 | 5.446 | 26 | alias (one transit deviates (epoch 19, 5.0σ; another planet's transit or a gap's edge?)) |
| 53.89105 d | 44.42 | 7.64 | 4.279 | 26 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
