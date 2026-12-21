# Kepler-139

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123450224 | 9 | 30 min, 10 min, 2 min | 63,307 | 2458683 to 2460533 |
| Kepler | kplr008008067 | 32 | 29 min, 59 s | 1,021,577 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 4.934 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-139 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | 80 | 5.31 | 0.02150 +0.00050 −0.00028 | 89.13 +0.61 −0.63 | 0.351 +0.193 −0.237 | 22.99 +1.38 −2.34 | 5.033 +0.032 −0.023 | 462 +22 −12 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 44 windows (the model integrates over the longer exposure).

**All missions on one line:** 80 times over 4.0 yr; T0 2455711.832924 ± 0.000449, P 15.77111972 ± 2.0e-5 d; χ²ᵣ 1.476, scatter 8.654 min (median error 5.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2195 ± 3170 ms/yr (ΔBIC 3.674).

![O − C of Kepler-139 b](figures/Kepler-139_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.821 +0.258 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.02132 +0.00064 −0.00051, i 88.81 +0.71 −0.64°, b 0.456 +0.165 −0.256, a/R★ 22.10 +2.11 −2.59.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1851 m/s, mass < 24.38 M Jup (95%), e held. The catalogue: K 1.28255 m/s, 0.02202446 M Jup, e 0.

![Kepler-139 b folded, Kepler](figures/Kepler-139_b_kepler_fold.svg)

## Kepler-139 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 6.39 | 0.02418 +0.00083 −0.00169 | 89.48 +0.24 −0.12 | 0.811 +0.054 −0.217 | 89.05 +31.45 −11.55 | 8.395 +0.164 −0.147 | 585 +41 −79 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.4 yr; T0 2455785.464541 ± 0.006580, P 157.06672804 ± 2.9e-3 d; χ²ᵣ 22.59, scatter 25.24 min (median error 6.39 min). Flags: excess scatter.

Period change (not significant): -949400 ± 613000 ms/yr (ΔBIC -52.11).

![O − C of Kepler-139 c](figures/Kepler-139_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.821 +0.258 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.02339 +0.00065 −0.00049, i 89.58 +0.07 −0.10°, b 0.741 +0.069 −0.067, a/R★ 102.31 +9.76 −11.97.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 970.9 m/s, mass < 27.49 M Jup (95%), e held. The catalogue: K 2.6217 m/s, 0.04090257 M Jup, e 0.

![Kepler-139 c folded, Kepler](figures/Kepler-139_c_kepler_fold.svg)

## Kepler-139 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| Kepler | 168 | folded (SNR 39.3) | — | 0.01823 +0.00089 −0.00075 | 86.13 +0.50 −0.45 | 0.941 +0.011 −0.018 | 13.97 +1.76 −1.33 | 1.554 +0.054 −0.047 | 332 +33 −27 | ok, 169 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 187 transits folded at one period: T0 2455695.34947 ± 0.0012, P 7.3057076 ± 0.0000209 d, 242 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.821 +0.258 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.01815 +0.00101 −0.00086, i 85.85 +0.41 −0.59°, b 0.958 +0.010 −0.012, a/R★ 13.23 +1.26 −1.55.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 718.9 m/s, mass < 7.411 M Jup (95%), e held. The catalogue: K 1.46015 m/s, 0.0062927 M Jup, e 0.

![Kepler-139 d folded, Kepler](figures/Kepler-139_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-139 b, Kepler-139 c, Kepler-139 d subtracted; 62,904 points over 1849.77 d, white noise 2727 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.3156 d | 605300 | 0.351 | 189.5 | 1 | residue (1 transit with data) |
| 66.14084 d | 600700 | 0.351 | 188.8 | 1 | residue (1 transit with data) |
| 73.85212 d | 591700 | 0.351 | 187.3 | 1 | residue (1 transit with data) |
| 75.34432 d | 581100 | 0.351 | 185.8 | 1 | residue (1 transit with data) |
| 49.23505 d | 198500 | 0.351 | 108.7 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 123.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 151.7σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-139 b, Kepler-139 c, Kepler-139 d subtracted; 1,018,249 points over 1459.45 d, white noise 487.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.683703 d | 9.65 | 6.43 | 7.783 | 747 | threshold (inconsistent depths: χ²/dof 2.2) |
| 6.751183 d | 16.42 | 7.88 | 7.547 | 186 | threshold (inconsistent depths: χ²/dof 1.8) |
| 5.085123 d | 15.48 | 6.08 | 6.997 | 251 | alias (inconsistent depths: χ²/dof 2.0) |
| 8.419278 d | 17.98 | 7.21 | 6.996 | 150 | alias (inconsistent depths: χ²/dof 2.1) |
| 3.812069 d | 31.64 | 1.06 | 6.401 | 201 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-139 b, Kepler-139 c, Kepler-139 d subtracted; 1,081,642 points over 5568.62 d, white noise 540.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.57109 d | 99.9 | 1.99 | 5.919 | 18 | alias |
| 49.67128 d | 68.1 | 2.12 | 5.549 | 31 | alias |
| 87.63029 d | 67.26 | 3.28 | 5.143 | 17 | candidate (single event: one transit carries 67% of the SNR²) |
| 86.68005 d | 63.73 | 3.01 | 4.749 | 19 | candidate |
| 46.14403 d | 58.62 | 1.91 | 4.693 | 34 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

