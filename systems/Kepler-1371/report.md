# Kepler-1371

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158840095 | 12 | 30 min, 2 min | 166,581 | 2458683 to 2460559 |
| Kepler | kplr010397751 | 16 | 29 min, 59 s | 92,575 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 8.117 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 6.612 mmag (an upper bound). ZTF r: 7.276 d in 1 of 11 seasons (not reliable), rms beyond its errors 5.218 mmag (an upper bound).

## Kepler-1371 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 363 | folded (SNR 13.6) | — | 0.01549 +0.00029 −0.00013 | 84.40 +0.33 −0.33 | 0.947 +0.009 −0.008 | 9.70 +0.59 −0.54 | 0.999 +0.080 −0.083 | 240 +9 −4 | ok, 362 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 392 transits folded at one period: T0 2455688.93487 ± 0.00203, P 3.4462280 ± 0.0000167 d, 63.8 ppm in the fold.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.536 +0.232 −0.164 g/cm³, every a/R★ from it): Rp/R★ 0.01548 +0.00026 −0.00012, i 84.50 +0.26 −0.20°, b 0.946 +0.009 −0.008, a/R★ 9.88 +0.48 −0.36 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 12820 m/s, mass < 92.45 M Jup (95%), e held.

![Kepler-1371 b folded, Kepler](figures/Kepler-1371_b_kepler_fold.svg)

## Kepler-1371 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 139 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 629 | folded (SNR 11.4) | — | 0.00686 +0.00036 −0.00031 | 87.78 +1.46 −1.50 | 0.296 +0.179 −0.194 | 7.60 +0.53 −0.45 | 1.914 +0.122 −0.111 | 47 +5 −4 | ok, 626 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 670 transits folded at one period: T0 2455690.19982 ± 0.00181, P 2.0054208 ± 0.00000868 d, 44.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.536 +0.232 −0.164 g/cm³, every a/R★ from it): Rp/R★ 0.00661 +0.00043 −0.00041, i 87.71 +1.44 −1.47°, b 0.278 +0.158 −0.174, a/R★ 6.89 +0.33 −0.25 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 12210 m/s, mass < 73.7 M Jup (95%), e held.

![Kepler-1371 c folded, Kepler](figures/Kepler-1371_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1371 b, Kepler-1371 c subtracted; 165,803 points over 1875.84 d, white noise 7943 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.39559 d | 2798 | 4.73 | 7.404 | 5 | candidate (odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (2002 and 4678 ppm): an eclipsing binary at 168.7912 d?) |
| 87.32185 d | 5831 | 1.73 | 7.325 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 92.96561 d | 5045 | 5.21 | 7.25 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 91.6038 d | 4802 | 5.19 | 7.114 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 81.52394 d | 6488 | 3.13 | 6.815 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1371 b, Kepler-1371 c subtracted; 92,281 points over 1450.04 d, white noise 168.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Listed: 2.905132 d (42.51 ppm, SNR 10.02, 431 transits); 5.431078 d (56.72 ppm, SNR 9.573, 230 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.905132 d | 42.51 | 2.45 | 10.02 | 431 | threshold (inconsistent depths: χ²/dof 1.4) |
| 5.431078 d | 56.72 | 2.36 | 9.573 | 230 | threshold |
| 4.288861 d | 45.11 | 2.37 | 8.549 | 291 | threshold |
| 10.86179 d | 75.77 | 1.9 | 8.048 | 116 | alias |
| 35.32352 d | 76.06 | 5.63 | 8.005 | 36 | threshold (inconsistent depths: χ²/dof 5.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1371 b, Kepler-1371 c subtracted; 258,109 points over 5594.69 d, white noise 176 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.37. Listed: 2.905133 d (41.81 ppm, SNR 9.969, 524 transits); 5.430914 d (56.92 ppm, SNR 9.26, 282 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.905133 d | 41.81 | 2.45 | 9.969 | 524 | threshold (inconsistent depths: χ²/dof 1.3) |
| 5.430914 d | 56.92 | 2.17 | 9.26 | 282 | threshold |
| 35.3238 d | 75.23 | 5.63 | 7.931 | 43 | candidate (inconsistent depths: χ²/dof 4.8) |
| 55.45385 d | 79.95 | 3.86 | 5.651 | 29 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 5.0) |
| 51.58679 d | 75.35 | 3.92 | 5.475 | 29 | alias (one transit deviates (epoch 4, 3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

