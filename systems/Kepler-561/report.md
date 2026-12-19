# Kepler-561

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270700432 | 4 | 2 min | 72,330 | 2460313 to 2460559 |
| Kepler | kplr008890783 | 34 | 29 min, 59 s | 1,182,860 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 12.46 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-561 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.92) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | 18 | 1.48 | 0.06787 +0.00050 −0.00057 | 89.65 +0.06 −0.05 | 0.419 +0.050 −0.063 | 68.95 +1.91 −1.80 | 6.353 +0.028 −0.031 | 4606 +68 −76 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.92; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 11 windows (the model integrates over the longer exposure).

**All missions on one line:** 18 times over 3.8 yr; T0 2455729.899889 ± 0.000614, P 58.36198897 ± 8.0e-5 d; χ²ᵣ 6.865, scatter 3.656 min (median error 1.48 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -469.4 ± 13200 ms/yr (ΔBIC 2.882).

![O − C of Kepler-561 b](figures/Kepler-561_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.801 +0.158 −0.152 g/cm³, every a/R★ from it): Rp/R★ 0.06793 +0.00063 −0.00061, i 89.64 +0.06 −0.06°, b 0.426 +0.055 −0.065, a/R★ 68.71 +1.95 −1.99.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 22000 m/s, mass < 524.7 M Jup (95%), e held.

![Kepler-561 b folded, Kepler](figures/Kepler-561_b_kepler_fold.svg)

## Kepler-561 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 66.4) | — | 0.02654 +0.00042 −0.00044 | 87.43 +0.27 −0.26 | 0.636 +0.037 −0.045 | 14.17 +0.60 −0.57 | 2.329 +0.029 −0.024 | 704 +23 −23 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455692.18112 ± 0.00204, P 5.3501634 ± 0.000026 d, 639 ppm in the fold.

Kepler fit: 111 of 222 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.801 +0.158 −0.152 g/cm³, every a/R★ from it): Rp/R★ 0.02580 +0.00074 −0.00077, i 87.18 +0.19 −0.20°, b 0.687 +0.030 −0.031, a/R★ 13.97 +0.40 −0.40.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 42970 m/s, mass < 470.3 M Jup (95%), e held.

![Kepler-561 c folded, Kepler](figures/Kepler-561_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-561 b, Kepler-561 c subtracted; 71,956 points over 246.344 d, white noise 13060 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.433232 d | 3571 | 1.37 | 6.148 | 15 | candidate |
| 1.923452 d | 2666 | 0.601 | 5.529 | 51 | candidate |
| 2.872302 d | 2476 | 1.05 | 5.498 | 34 | candidate |
| 4.760708 d | 3716 | 0.728 | 5.464 | 21 | candidate |
| 1.193297 d | 1383 | 1.23 | 5.297 | 84 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-561 b, Kepler-561 c subtracted; 1,179,549 points over 1459.46 d, white noise 1048 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.77553 d | 248.7 | 2.54 | 7.278 | 15 | threshold (one transit deviates (epoch 10, 4.7σ; another planet's transit or a gap's edge?)) |
| 87.92304 d | 155.8 | 5.13 | 6.311 | 12 | alias |
| 4.589258 d | 57.56 | 1.92 | 6.111 | 257 | alias |
| 2.963814 d | 63.88 | 0.979 | 6.049 | 265 | candidate |
| 1.16459 d | 24.15 | 2.37 | 5.659 | 1017 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-561 b, Kepler-561 c subtracted; 1,252,030 points over 5594.69 d, white noise 1060 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.77482 d | 247.7 | 2.54 | 7.51 | 16 | alias (one transit deviates (epoch 10, 5.1σ; another planet's transit or a gap's edge?)) |
| 87.92314 d | 155.4 | 5.13 | 6.497 | 13 | alias |
| 4.589254 d | 57.52 | 1.92 | 6.226 | 279 | alias |
| 25.14012 d | 180.1 | 1.08 | 6.195 | 37 | alias (one transit deviates (epoch 7, 5.8σ; another planet's transit or a gap's edge?)) |
| 24.50787 d | 169.9 | 1.18 | 5.98 | 39 | alias (one transit deviates (epoch 36, 6.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

