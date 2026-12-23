# Kepler-74

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137903329 | 8 | 2 min | 147,117 | 2459391 to 2460559 |
| Kepler | kplr006046540 | 22 | 29 min, 59 s | 480,737 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 16.85 ppt. ZTF r: 15.68 d in 1 of 2 seasons (not reliable), rms beyond its errors 3.376 mmag (an upper bound).

## Kepler-74 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | folded (SNR 21.5) | — | 0.10208 +0.00315 −0.00309 | 86.61 +0.31 −0.32 | 0.777 +0.031 −0.038 | 13.11 +0.63 −0.66 | 3.363 +0.092 −0.091 | 10421 +653 −620 | ok, 27 windows |
| Kepler | 165 | 165 | 0.82 | 0.09095 +0.00028 −0.00033 | 87.30 +0.04 −0.05 | 0.710 +0.008 −0.006 | 15.05 +0.11 −0.14 | 3.093 +0.008 −0.007 | 8271 +50 −60 | ok, 165 windows |

TESS: too shallow to time transit by transit; all 33 transits folded at one period: T0 2459973.68772 ± 0.00241, P 7.3406393 ± 0.0000524 d, 8950 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 39 windows (the model integrates over the longer exposure).

**All missions on one line:** 165 times over 4.0 yr; T0 2455694.076520 ± 0.000044, P 7.34071423 ± 7.8e-7 d; χ²ᵣ 1.056, scatter 0.8496 min (median error 0.82 min). Flags: period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -624.6 ± 133 ms/yr (ΔBIC -18.14).

![O − C of Kepler-74 b](figures/Kepler-74_b_oc.svg)

**Transits and velocities in one fit** (17 velocities: SOPHIE · Hebrard 2013, 12; HARPS-N · Hebrard 2013, 5; left out as too coarse for this planet: Gaia RVS): K 59.75 +8.91 −8.96 m/s, mass 0.6246 +0.0952 −0.0938 M Jup (198.5 M⊕), e 0.195 +0.030 −0.034, ω 74.7 +18.7 −13.1°. The catalogue: K 59 m/s, 0.63 M Jup, e 0.

**Long baseline:** 167 times over 15.21 yr (Kepler 165, TESS 2): dP/dt -582 ± 89.1 ms/yr (ΔBIC -37.56). Flag: period change candidate (a candidate, not a detection: apsidal precession, a companion's pull and the star's acceleration along the line of sight give the same curve).

![All published times of Kepler-74 b](figures/Kepler-74_b_baseline.svg)

![Kepler-74 b folded, TESS](figures/Kepler-74_b_tess_fold.svg)

![Kepler-74 b folded, Kepler](figures/Kepler-74_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-74 b subtracted; 146,556 points over 1168.55 d, white noise 16580 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.00707 d | 7171 | 6.09 | 6.507 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 6.140613 d | 4552 | 0.617 | 5.947 | 35 | unstable |
| 96.20005 d | 8577 | 1.72 | 5.739 | 3 | candidate |
| 9.761246 d | 3585 | 1.62 | 5.728 | 20 | candidate |
| 21.92337 d | 4250 | 1.81 | 5.268 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-74 b subtracted; 479,694 points over 1459.45 d, white noise 235.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.340764 d | 153.7 | 0.941 | 10.84 | 38 | residue |
| 29.36319 d | 427.1 | 0.469 | 10.58 | 10 | residue |
| 14.68157 d | 169.5 | 0.976 | 8.712 | 20 | residue (odd/even depths differ by 4.3σ (266 and 95 ppm): an eclipsing binary at 29.3631 d?) |
| 3.670377 d | 72.32 | 1.27 | 8.346 | 231 | residue (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 4.7σ; odd/even depths differ by 6.8σ (13 and 130 ppm): an eclipsing binary at 7.3408 d?) |
| 58.72683 d | 258 | 1.54 | 8.343 | 21 | threshold |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-74 b subtracted; 626,451 points over 5594.69 d, white noise 242.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.340432 d | 360.9 | 0.733 | 22.43 | 65 | residue (inconsistent depths: χ²/dof 2.9; odd/even transits offset by 7.3 min (8.7σ): an eccentric eclipsing binary at 14.6809 d?) |
| 14.68102 d | 390.2 | 0.701 | 17.09 | 37 | residue (one transit deviates (epoch 29, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ (489 and 300 ppm): an eclipsing binary at 29.3620 d?; odd/even transits offset by -5.1 min (3.7σ): an eccentric eclipsing binary at 29.3620 d?) |
| 29.3622 d | 754.2 | 0.356 | 16.68 | 19 | residue (one transit deviates (epoch 14, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ) |
| 3.670214 d | 178.6 | 0.742 | 15.72 | 133 | residue (one transit deviates (epoch 118, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.7σ (2 and 359 ppm): an eclipsing binary at 7.3404 d?) |
| 51.39565 d | 570.3 | 0.808 | 14.52 | 10 | threshold (odd/even transits offset by -6.2 min (5.4σ): an eccentric eclipsing binary at 102.7913 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

