# Kepler-148

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159171904 | 2 | 2 min | 30,734 | 2460480 to 2460559 |
| Kepler | kplr009946525 | 32 | 29 min, 59 s | 1,052,296 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 26.04 ppt. ZTF g: 8.45 d in 1 of 9 seasons (not reliable), rms beyond its errors 8.671 mmag (an upper bound). ZTF r: no period in 11 seasons, rms beyond its errors 6.896 mmag (an upper bound).

## Kepler-148 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 684 | folded (SNR 34.3) | — | 0.01934 +0.00068 −0.00069 | 87.40 +1.41 −1.15 | 0.331 +0.124 −0.177 | 7.28 +0.28 −0.33 | 1.753 +0.048 −0.050 | 374 +27 −26 | ok, 171 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 742 transits folded at one period: T0 2455694.88298 ± 0.00153, P 1.7293705 ± 0.00000626 d, 390 ppm in the fold.

Kepler fit: 171 of 682 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.415 +0.146 −0.148 g/cm³, every a/R★ from it): Rp/R★ 0.01770 +0.00210 −0.00211, i 86.96 +1.94 −1.95°, b 0.383 +0.245 −0.243, a/R★ 7.25 +0.14 −0.15.

**Velocities:** no velocities.

![Kepler-148 b folded, Kepler](figures/Kepler-148_b_kepler_fold.svg)

## Kepler-148 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 284 | 261 | 5.71 | 0.03937 +0.00062 −0.00062 | 88.39 +0.68 −0.52 | 0.362 +0.098 −0.143 | 12.94 +0.58 −0.59 | 2.408 +0.025 −0.025 | 1550 +49 −48 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler fit: 87 of 261 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 261 times over 4.0 yr; T0 2455788.388417 ± 0.000266, P 4.18004590 ± 2.7e-6 d; χ²ᵣ 1.372, scatter 7.354 min (median error 5.71 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 435.2 ± 443 ms/yr (ΔBIC 4.24).

![O − C of Kepler-148 c](figures/Kepler-148_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.415 +0.146 −0.148 g/cm³, every a/R★ from it): Rp/R★ 0.03946 +0.00088 −0.00084, i 88.74 +0.55 −0.40°, b 0.289 +0.086 −0.124, a/R★ 13.07 +0.26 −0.27.

**Velocities:** no velocities.

![Kepler-148 c folded, Kepler](figures/Kepler-148_c_kepler_fold.svg)

## Kepler-148 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | 24 | 1.49 | 0.09605 +0.00087 −0.00099 | 89.43 +0.03 −0.03 | 0.691 +0.019 −0.023 | 69.96 +1.68 −1.44 | 4.816 +0.029 −0.028 | 9225 +168 −189 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 15 windows (the model integrates over the longer exposure).

**All missions on one line:** 24 times over 3.8 yr; T0 2455780.784902 ± 0.000226, P 51.84691724 ± 2.9e-5 d; χ²ᵣ 1.15, scatter 1.494 min (median error 1.49 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2900 ± 4910 ms/yr (ΔBIC 2.777).

![O − C of Kepler-148 d](figures/Kepler-148_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.415 +0.146 −0.148 g/cm³, every a/R★ from it): Rp/R★ 0.09610 +0.00083 −0.00092, i 89.43 +0.03 −0.03°, b 0.691 +0.019 −0.019, a/R★ 70.01 +1.38 −1.46.

**Velocities:** no velocities.

![Kepler-148 d folded, Kepler](figures/Kepler-148_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-148 b, Kepler-148 c, Kepler-148 d subtracted; 30,560 points over 79.3181 d, white noise 29540 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.079555 d | 9747 | 0.249 | 5.393 | 36 | candidate |
| 0.7070852 d | 4204 | 0.804 | 5.321 | 59 | candidate |
| 0.9429302 d | 3652 | 1.26 | 5.034 | 44 | candidate |
| 1.275208 d | 5541 | 0.76 | 4.976 | 32 | candidate |
| 10.82719 d | 16090 | 0.898 | 4.925 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-148 b, Kepler-148 c, Kepler-148 d subtracted; 1,049,620 points over 1459.46 d, white noise 1931 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.90405 d | 189.1 | 7.78 | 7.062 | 18 | residue |
| 32.05017 d | 128.5 | 7.49 | 6.771 | 38 | candidate |
| 46.60011 d | 136.4 | 9.75 | 6.764 | 26 | alias (one transit deviates (epoch 27, 4.1σ; another planet's transit or a gap's edge?)) |
| 4.984366 d | 55.04 | 5.46 | 5.759 | 238 | alias (inconsistent depths: χ²/dof 1.7) |
| 1.869251 d | 44.49 | 3.62 | 5.747 | 637 | alias (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-148 b, Kepler-148 c, Kepler-148 d subtracted; 1,080,699 points over 5594.69 d, white noise 1940 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.90523 d | 189.7 | 7.78 | 7.123 | 20 | candidate |
| 46.5986 d | 136.1 | 9.94 | 6.853 | 29 | alias (inconsistent depths: χ²/dof 2.6) |
| 32.05088 d | 126.1 | 7.49 | 6.677 | 40 | alias |
| 26.87633 d | 190.2 | 3.53 | 6.46 | 46 | alias |
| 1.662621 d | 66.83 | 1.52 | 5.773 | 722 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

