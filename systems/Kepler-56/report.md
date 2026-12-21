# Kepler-56

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138430034 | 10 | 30 min, 2 min | 150,319 | 2458683 to 2460559 |
| Kepler | kplr006448890 | 25 | 29 min, 59 s | 650,422 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.826 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 7.179 mmag (an upper bound).

## Kepler-56 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 25.8) | — | 0.01166 +0.00049 −0.00050 | 82.91 +1.01 −0.93 | 0.655 +0.053 −0.069 | 5.29 +0.26 −0.25 | 11.812 +0.511 −0.498 | 136 +12 −11 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 116 transits folded at one period: T0 2455693.16332 ± 0.00983, P 10.4999193 ± 0.000243 d, 134 ppm in the fold.

Kepler fit: 36 of 106 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.025 +0.003 −0.003 g/cm³, every a/R★ from it): Rp/R★ 0.01580 +0.00053 −0.00071, i 81.40 +0.65 −0.66°, b 0.788 +0.028 −0.035, a/R★ 5.26 +0.22 −0.22.

**Transits and velocities in one fit** (45 velocities: HIRES · Weiss 2024, 27; HARPN HARPN · DRS 3.3.12, 18; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 15.52 m/s, mass < 0.1832 M Jup (95%), e 0.301 +0.398 −0.228 (consistent with zero: under 0.789 at 95%). The catalogue: K 7.54628 m/s, 0.07 M Jup, e 0.04. Also fitted as velocity signals: Kepler-56 d (K 99.9 m/s), Kepler-56 c (K 38.7 m/s).

![Kepler-56 b folded, Kepler](figures/Kepler-56_b_kepler_fold.svg)

## Kepler-56 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | 41 | 22.8 | 0.02388 +0.00079 −0.00061 | 84.10 +0.43 −0.54 | 0.850 +0.022 −0.020 | 8.28 +0.44 −0.52 | 11.350 +0.171 −0.204 | 570 +38 −29 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 17 windows (the model integrates over the longer exposure).

**All missions on one line:** 41 times over 4.0 yr; T0 2455750.691613 ± 0.006440, P 21.40545727 ± 2.9e-4 d; χ²ᵣ 6.703, scatter 64.18 min (median error 22.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -23150 ± 54400 ms/yr (ΔBIC 2.5).

![O − C of Kepler-56 c](figures/Kepler-56_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.025 +0.003 −0.003 g/cm³, every a/R★ from it): Rp/R★ 0.02316 +0.00053 −0.00049, i 84.27 +0.32 −0.36°, b 0.844 +0.017 −0.016, a/R★ 8.46 +0.35 −0.36.

**Transits and velocities in one fit** (46 velocities: HIRES · Weiss 2024, 28; HARPN HARPN · DRS 3.3.12, 18; left out as too coarse for this planet: Gaia RVS): K 37.63 +1.50 −1.51 m/s, mass 0.6112 +0.0481 −0.0434 M Jup (194.2 M⊕), e 0.073 +0.054 −0.046 (consistent with zero: under 0.162 at 95%). The catalogue: K 38.51586 m/s, 0.57 M Jup, e 0. Also fitted as velocity signals: Kepler-56 d (K 97.5 m/s), Kepler-56 b (K 7.5 m/s). The sampler did not converge: the uncertainties are approximate.

![Kepler-56 c folded, Kepler](figures/Kepler-56_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-56 b, Kepler-56 c subtracted; 149,471 points over 1875.84 d, white noise 3141 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.63326 d | 1556 | 6.82 | 6.857 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 81.04763 d | 1184 | 6.87 | 6.797 | 3 | alias |
| 6.825908 d | 429.7 | 2.85 | 6.011 | 41 | candidate (one transit deviates (epoch 5, 4.5σ; another planet's transit or a gap's edge?)) |
| 7.297778 d | 306.6 | 6.37 | 5.995 | 37 | alias (one transit deviates (epoch 229, 4.0σ; another planet's transit or a gap's edge?)) |
| 95.40941 d | 1086 | 6.28 | 5.766 | 4 | alias (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-56 b, Kepler-56 c subtracted; 648,349 points over 1470.43 d, white noise 166.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.37501 d | 108.1 | 13.8 | 10.27 | 18 | candidate (one transit deviates (epoch 16, 4.3σ; another planet's transit or a gap's edge?)) |
| 8.807635 d | 44.78 | 10.5 | 9.894 | 129 | alias (inconsistent depths: χ²/dof 2.6) |
| 8.531012 d | 57.5 | 6.11 | 9.733 | 131 | alias (inconsistent depths: χ²/dof 2.3) |
| 1.421361 d | 17.76 | 10.7 | 9.721 | 785 | threshold (inconsistent depths: χ²/dof 2.3) |
| 1.785909 d | 45.04 | 1.92 | 9.646 | 622 | candidate (inconsistent depths: χ²/dof 2.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-56 b, Kepler-56 c subtracted; 798,353 points over 5605.67 d, white noise 404.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.421375 d | 17.91 | 10.5 | 10.4 | 973 | alias (inconsistent depths: χ²/dof 2.2) |
| 86.19869 d | 179.4 | 7.14 | 9.969 | 15 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 16, 5.1σ; another planet's transit or a gap's edge?)) |
| 98.16318 d | 123.9 | 12.7 | 9.327 | 14 | candidate (one transit deviates (epoch 7, 3.5σ; another planet's transit or a gap's edge?)) |
| 8.528808 d | 36.18 | 11.9 | 9.192 | 160 | alias (inconsistent depths: χ²/dof 2.3) |
| 9.055523 d | 55.45 | 4.88 | 8.418 | 150 | alias (inconsistent depths: χ²/dof 2.0) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

