# Kepler-450

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27534138 | 13 | 30 min, 2 min, 3 min | 188,016 | 2458683 to 2460584 |
| Kepler | kplr012314973 | 39 | 29 min, 59 s | 1,453,733 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 12 sectors; 5-95 % range 1.958 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-450 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 16.5) | — | 0.03097 +0.00113 −0.00111 | 89.08 +0.50 −0.39 | 0.418 +0.136 −0.211 | 26.00 +1.67 −1.94 | 7.897 +0.215 −0.247 | 959 +71 −67 | ok, 10 windows |
| Kepler | 40 | 39 | 1.35 | 0.03460 +0.00022 −0.00013 | 89.64 +0.26 −0.27 | 0.175 +0.122 −0.125 | 27.49 +0.37 −0.80 | 8.070 +0.015 −0.014 | 1197 +15 −9 | ok, 39 windows |

TESS: too shallow to time transit by transit; all 16 transits folded at one period: T0 2459647.87196 ± 0.00648, P 28.4551448 ± 0.000336 d, 893 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 35 windows (the model integrates over the longer exposure).

**All missions on one line:** 39 times over 3.9 yr; T0 2455834.898525 ± 0.000322, P 28.45488446 ± 2.6e-5 d; χ²ᵣ 4.49, scatter 3.145 min (median error 1.35 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1360 ± 4320 ms/yr (ΔBIC 3.219).

![O − C of Kepler-450 b](figures/Kepler-450_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.453 +0.041 −0.047 g/cm³, every a/R★ from it): Rp/R★ 0.03456 +0.00029 −0.00027, i 89.39 +0.28 −0.24°, b 0.285 +0.099 −0.128, a/R★ 26.86 +0.79 −0.97.

**Transits and velocities in one fit** (12 velocities: Gaia RVS, 12): the sets are too coarse for this planet: K < 2851 m/s, mass < 51.71 M Jup (95%), e held.

**Long baseline:** 42 times over 14.72 yr (Kepler 39, TESS 3): dP/dt 2581 ± 1150 ms/yr (ΔBIC -1.337). No flag.

![All published times of Kepler-450 b](figures/Kepler-450_b_baseline.svg)

![Kepler-450 b folded, TESS](figures/Kepler-450_b_tess_fold.svg)

![Kepler-450 b folded, Kepler](figures/Kepler-450_b_kepler_fold.svg)

## Kepler-450 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | 59 | 9.46 | 0.01547 +0.00030 −0.00025 | 88.86 +0.73 −0.58 | 0.337 +0.140 −0.207 | 17.05 +0.87 −1.10 | 6.620 +0.055 −0.052 | 239 +9 −8 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

Kepler fit: 20 of 59 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 59 times over 4.0 yr; T0 2455802.250819 ± 0.001160, P 15.41317887 ± 4.7e-5 d; χ²ᵣ 2.247, scatter 19.79 min (median error 9.46 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6079 ± 7410 ms/yr (ΔBIC 2.567).

![O − C of Kepler-450 c](figures/Kepler-450_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.453 +0.041 −0.047 g/cm³, every a/R★ from it): Rp/R★ 0.01439 +0.00044 −0.00039, i 88.98 +0.45 −0.38°, b 0.316 +0.105 −0.133, a/R★ 17.85 +0.53 −0.65.

**Transits and velocities in one fit** (12 velocities: Gaia RVS, 12): the sets are too coarse for this planet: K < 3155 m/s, mass < 42.56 M Jup (95%), e held.

![Kepler-450 c folded, Kepler](figures/Kepler-450_c_kepler_fold.svg)

## Kepler-450 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 4.12) | — | — | — | — | — | — | — | not run |
| Kepler | 153 | not recovered (fold SNR 6.76) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.76; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-450 b, Kepler-450 c, Kepler-450 d subtracted; 187,097 points over 1900.95 d, white noise 2046 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.286988 d | 326.8 | 1.41 | 6.025 | 47 | candidate |
| 5.784411 d | 224 | 2.48 | 5.783 | 55 | candidate |
| 11.56813 d | 363.2 | 1.73 | 5.71 | 29 | residue |
| 59.14024 d | 511.9 | 4.4 | 5.495 | 5 | alias |
| 68.64696 d | 713.7 | 3.15 | 5.476 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-450 b, Kepler-450 c, Kepler-450 d subtracted; 1,448,531 points over 1470.43 d, white noise 308.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.94606 d | 67.65 | 13.2 | 6.708 | 15 | candidate |
| 4.794855 d | 17.22 | 10.5 | 6.396 | 248 | alias (one transit deviates (epoch 272, 5.1σ; another planet's transit or a gap's edge?)) |
| 1.5914 d | 9.721 | 10.8 | 6.39 | 751 | alias (inconsistent depths: χ²/dof 1.2) |
| 8.368307 d | 18.19 | 14.5 | 6.066 | 146 | alias (one transit deviates (epoch 132, 3.8σ; another planet's transit or a gap's edge?)) |
| 4.684808 d | 12.38 | 17.3 | 5.949 | 257 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-450 b, Kepler-450 c, Kepler-450 d subtracted; 1,636,352 points over 5630.8 d, white noise 312.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.94743 d | 68.36 | 13.2 | 7.511 | 19 | threshold |
| 4.79503 d | 18.37 | 8.09 | 6.633 | 315 | alias |
| 8.368403 d | 21.78 | 9.72 | 6.584 | 181 | alias |
| 1.215488 d | 14.09 | 1.2 | 6.165 | 1118 | alias |
| 1.591968 d | 14.1 | 1.83 | 6.074 | 938 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

