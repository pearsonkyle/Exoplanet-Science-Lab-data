# Kepler-205

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399822422 | 9 | 30 min, 2 min | 125,711 | 2458683 to 2460533 |
| Kepler | kplr006425957 | 27 | 29 min, 59 s | 874,818 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 5.134 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.531 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 4.637 mmag (an upper bound).

## Kepler-205 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 83 | not recovered (fold SNR 6.89) | — | — | — | — | — | — | — | not run |
| Kepler | 347 | folded (SNR 84.9) | — | 0.02134 +0.00039 −0.00036 | 88.68 +0.78 −0.63 | 0.264 +0.110 −0.152 | 11.38 +0.31 −0.40 | 1.827 +0.018 −0.017 | 455 +17 −15 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 384 transits folded at one period: T0 2455673.46536 ± 0.0016, P 2.7556381 ± 0.0000106 d, 462 ppm in the fold.

Kepler fit: 116 of 347 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.565 +0.268 −0.300 g/cm³, every a/R★ from it): Rp/R★ 0.02067 +0.00052 −0.00052, i 88.93 +0.66 −0.66°, b 0.211 +0.119 −0.130, a/R★ 11.27 +0.28 −0.33.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1992 m/s, mass < 9.766 M Jup (95%), e held.

![Kepler-205 b folded, Kepler](figures/Kepler-205_b_kepler_fold.svg)

## Kepler-205 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.88) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 48 | 5.91 | 0.02552 +0.00039 −0.00035 | 89.10 +0.07 −0.07 | 0.668 +0.030 −0.035 | 42.36 +1.54 −1.37 | 2.849 +0.040 −0.036 | 651 +20 −18 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.88; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**All missions on one line:** 48 times over 3.9 yr; T0 2455777.306202 ± 0.000713, P 20.30654783 ± 3.4e-5 d; χ²ᵣ 2.033, scatter 8.566 min (median error 5.91 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1478 ± 5520 ms/yr (ΔBIC 3.725).

![O − C of Kepler-205 c](figures/Kepler-205_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.565 +0.268 −0.300 g/cm³, every a/R★ from it): Rp/R★ 0.02550 +0.00040 −0.00040, i 89.08 +0.05 −0.06°, b 0.683 +0.023 −0.024, a/R★ 42.67 +1.04 −1.23.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 2352 m/s, mass < 22.76 M Jup (95%), e held.

![Kepler-205 c folded, Kepler](figures/Kepler-205_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-205 b, Kepler-205 c subtracted; 125,191 points over 1849.77 d, white noise 5020 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.16863 d | 3612 | 1.91 | 6.411 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 68.15251 d | 3669 | 2.25 | 6.201 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 93.94349 d | 2943 | 3.44 | 6.185 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 34.07736 d | 2253 | 2.06 | 5.88 | 5 | alias (single event: one transit carries 53% of the SNR²) |
| 49.29593 d | 2210 | 2.07 | 5.859 | 5 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-205 b, Kepler-205 c subtracted; 872,590 points over 1437.39 d, white noise 692.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.21318 d | 133.7 | 3.07 | 6.098 | 12 | alias (one transit deviates (epoch 15, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (244 and 46 ppm): an eclipsing binary at 170.4264 d?) |
| 89.76358 d | 249.8 | 0.854 | 5.99 | 9 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 6, 4.9σ; another planet's transit or a gap's edge?)) |
| 76.4613 d | 141.8 | 2.31 | 5.754 | 12 | alias |
| 42.71028 d | 138.3 | 1.25 | 5.446 | 17 | candidate |
| 95.02824 d | 102.9 | 3.9 | 4.833 | 9 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-205 b, Kepler-205 c subtracted; 998,099 points over 5579.6 d, white noise 704.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.55882 d | 210.7 | 0.559 | 6.203 | 17 | alias |
| 89.76238 d | 241.8 | 0.774 | 5.97 | 12 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 6, 5.7σ; another planet's transit or a gap's edge?)) |
| 42.70943 d | 112.9 | 1.78 | 5.703 | 29 | candidate |
| 44.3086 d | 95.1 | 2.47 | 5.4 | 22 | alias |
| 29.416 d | 101.2 | 1.39 | 5.339 | 36 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

