# Kepler-81

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270611154 | 4 | 2 min | 73,842 | 2460313 to 2460559 |
| Kepler | kplr007287995 | 29 | 29 min, 59 s | 911,691 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 21.41 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 4.955 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 3.065 mmag (an upper bound).

## Kepler-81 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 4.24) | — | — | — | — | — | — | — | not run |
| Kepler | 184 | 165 | 6.2 | 0.03400 +0.00213 −0.00090 | 88.79 +0.75 −1.09 | 0.388 +0.243 −0.228 | 18.42 +1.27 −2.72 | 2.374 +0.037 −0.034 | 1156 +150 −61 | ok, not converged, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.24; 7.1 and above the same search at other phases are needed).

Kepler fit: 83 of 165 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 165 times over 4.0 yr; T0 2455801.912352 ± 0.000367, P 5.95489107 ± 5.2e-6 d; χ²ᵣ 1.327, scatter 7.813 min (median error 6.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): -387.7 ± 895 ms/yr (ΔBIC 4.857).

![O − C of Kepler-81 b](figures/Kepler-81_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.006 +0.360 −0.524 g/cm³, every a/R★ from it): Rp/R★ 0.03381 +0.00093 −0.00085, i 89.50 +0.34 −0.56°, b 0.173 +0.176 −0.118, a/R★ 19.58 +0.57 −0.89.

**Velocities:** no velocities.

![Kepler-81 b folded, Kepler](figures/Kepler-81_b_kepler_fold.svg)

## Kepler-81 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | 82 | 8.38 | 0.03219 +0.00196 −0.00096 | 89.31 +0.51 −0.71 | 0.376 +0.255 −0.270 | 31.02 +2.23 −5.09 | 2.855 +0.063 −0.052 | 1036 +130 −61 | ok, not converged, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 82 times over 4.0 yr; T0 2455760.699349 ± 0.000789, P 12.03990132 ± 2.1e-5 d; χ²ᵣ 1.826, scatter 12.37 min (median error 8.38 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 394.1 ± 3630 ms/yr (ΔBIC 4.385).

![O − C of Kepler-81 c](figures/Kepler-81_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.006 +0.360 −0.524 g/cm³, every a/R★ from it): Rp/R★ 0.03187 +0.00102 −0.00094, i 89.29 +0.22 −0.23°, b 0.388 +0.104 −0.113, a/R★ 31.31 +0.91 −1.43.

**Velocities:** no velocities.

![Kepler-81 c folded, Kepler](figures/Kepler-81_c_kepler_fold.svg)

## Kepler-81 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 10.2) | — | 0.01645 +0.00106 −0.00108 | 89.16 +0.22 −0.27 | 0.687 +0.100 −0.114 | 46.70 +5.53 −6.52 | 2.565 +0.107 −0.124 | 271 +36 −34 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455694.40282 ± 0.00269, P 20.8378538 ± 0.000133 d, 223 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.006 +0.360 −0.524 g/cm³, every a/R★ from it): Rp/R★ 0.01602 +0.00170 −0.00173, i 89.21 +0.17 −0.14°, b 0.621 +0.097 −0.131, a/R★ 45.14 +1.31 −2.06.

**Velocities:** no velocities.

![Kepler-81 d folded, Kepler](figures/Kepler-81_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-81 b, Kepler-81 c, Kepler-81 d subtracted; 73,507 points over 246.344 d, white noise 22090 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.892263 d | 4963 | 1.15 | 5.927 | 27 | candidate |
| 3.626209 d | 4862 | 0.955 | 5.27 | 27 | candidate |
| 2.277503 d | 6099 | 0.342 | 5.233 | 47 | candidate |
| 0.7401943 d | 3097 | 0.407 | 4.959 | 138 | candidate |
| 0.8717833 d | 3859 | 0.298 | 4.922 | 119 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-81 b, Kepler-81 c, Kepler-81 d subtracted; 909,357 points over 1459.46 d, white noise 1621 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.78. Listed: 71.16695 d (322.9 ppm, SNR 6.682, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.60529 d | 201.4 | 6.25 | 8.834 | 20 | residue (inconsistent depths: χ²/dof 2.8) |
| 24.03581 d | 273.4 | 1.42 | 8.066 | 42 | alias |
| 71.16695 d | 322.9 | 2.2 | 6.682 | 15 | candidate (one transit deviates (epoch 1, 4.1σ; another planet's transit or a gap's edge?)) |
| 69.79793 d | 277.8 | 2.79 | 6.322 | 13 | alias |
| 21.28788 d | 162.6 | 2.12 | 6.062 | 48 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-81 b, Kepler-81 c, Kepler-81 d subtracted; 983,291 points over 5594.69 d, white noise 1635 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.60594 d | 205 | 6.25 | 9.075 | 22 | residue (one transit deviates (epoch 7, 3.1σ; another planet's transit or a gap's edge?)) |
| 95.28339 d | 290.8 | 4.12 | 7.793 | 11 | alias (inconsistent depths: χ²/dof 4.4) |
| 71.16841 d | 304.7 | 2.38 | 6.754 | 17 | alias (inconsistent depths: χ²/dof 3.7) |
| 33.69505 d | 150.7 | 4.02 | 6.564 | 35 | candidate (inconsistent depths: χ²/dof 2.6) |
| 21.28814 d | 153.5 | 2.3 | 6.081 | 54 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

