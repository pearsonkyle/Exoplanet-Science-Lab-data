# Kepler-491

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158388163 | 9 | 30 min, 2 min | 141,762 | 2458683 to 2460533 |
| Kepler | kplr006849046 | 22 | 29 min, 59 s | 480,732 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 8.99 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 13.66 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 12.55 mmag (an upper bound).

## Kepler-491 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | folded (SNR 35.3) | — | 0.08330 +0.00174 −0.00183 | 87.90 +0.56 −0.53 | 0.417 +0.085 −0.102 | 11.32 +0.42 −0.44 | 2.855 +0.048 −0.045 | 6939 +292 −302 | ok, 51 windows |
| Kepler | 282 | 282 | 0.622 | 0.08106 +0.00025 −0.00029 | 87.46 +0.11 −0.09 | 0.484 +0.013 −0.017 | 10.89 +0.10 −0.08 | 2.872 +0.005 −0.005 | 6570 +41 −48 | ok, 282 windows |

TESS: too shallow to time transit by transit; all 63 transits folded at one period: T0 2459610.03254 ± 0.00232, P 4.2253841 ± 0.0000184 d, 6690 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 70 windows (the model integrates over the longer exposure).

**All missions on one line:** 282 times over 4.0 yr; T0 2455650.847614 ± 0.000025, P 4.22538435 ± 2.6e-7 d; χ²ᵣ 1.014, scatter 0.8242 min (median error 0.622 min). No flag.

No period stands out in the O − C.

Period change (not significant): 59.37 ± 44.8 ms/yr (ΔBIC 3.862).

![O − C of Kepler-491 b](figures/Kepler-491_b_oc.svg)

**Transits and velocities in one fit** (18 velocities: Gaia RVS, 18): the sets are too coarse for this planet: K < 9209 m/s, mass < 78.93 M Jup (95%), e held.

**Long baseline:** 309 times over 15.22 yr (Kepler 282, TESS 27): dP/dt 0.08393 ± 13.6 ms/yr (ΔBIC 5.733). No flag; Q′★ above 5.5e+1 (95%) if the planet raises the tide.

![All published times of Kepler-491 b](figures/Kepler-491_b_baseline.svg)

![Kepler-491 b folded, TESS](figures/Kepler-491_b_tess_fold.svg)

![Kepler-491 b folded, Kepler](figures/Kepler-491_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-491 b subtracted; 141,166 points over 1849.77 d, white noise 9478 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.28208 d | 3356 | 4.28 | 7.003 | 4 | candidate |
| 75.09371 d | 3807 | 5.12 | 6.594 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 77.89313 d | 3549 | 3.97 | 6.341 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 54.23151 d | 2669 | 5.6 | 6.301 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 64.92303 d | 3272 | 3.65 | 6.229 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-491 b subtracted; 479,674 points over 1459.45 d, white noise 176 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Listed: 21.12715 d (520.3 ppm, SNR 16.79, 12 transits); 0.8450805 d (111.2 ppm, SNR 14.04, 350 transits); 25.35225 d (442.3 ppm, SNR 13.62, 12 transits); 0.6036294 d (64.79 ppm, SNR 11.95, 488 transits); 19.71825 d (316.3 ppm, SNR 11.76, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.225376 d | 492.9 | 0.214 | 29.01 | 70 | residue |
| 8.450801 d | 488.3 | 0.249 | 20.99 | 34 | residue (odd/even transits offset by 1.6 min (5.1σ): an eccentric eclipsing binary at 16.9016 d?) |
| 2.112688 d | 239.8 | 0.221 | 20.24 | 141 | residue (odd/even depths differ by 19.2σ (22 and 481 ppm): an eclipsing binary at 4.2254 d?) |
| 12.67619 d | 471.6 | 0.285 | 18.53 | 24 | residue |
| 1.408468 d | 163.7 | 0.235 | 17.4 | 212 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-491 b subtracted; 621,039 points over 5568.63 d, white noise 184.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.53. Listed: 21.1271 d (544.2 ppm, SNR 16.95, 23 transits); 0.8450822 d (99.65 ppm, SNR 14.41, 578 transits); 25.3522 d (430.9 ppm, SNR 13.57, 19 transits); 0.6036297 d (65.57 ppm, SNR 12.64, 813 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.225394 d | 513 | 0.197 | 29.25 | 115 | residue |
| 8.450718 d | 526.6 | 0.208 | 21.57 | 56 | residue |
| 2.112688 d | 244.4 | 0.221 | 20.6 | 231 | residue (odd/even depths differ by 19.3σ (25 and 488 ppm): an eclipsing binary at 4.2254 d?) |
| 12.6762 d | 487.5 | 0.285 | 18.8 | 38 | residue |
| 1.408464 d | 182.8 | 0.2 | 18.2 | 350 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

