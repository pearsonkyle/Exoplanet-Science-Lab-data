# Kepler-849

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417659078 | 11 | 30 min, 10 min, 2 min | 97,271 | 2458683 to 2460559 |
| Kepler | kplr011027624 | 18 | 29 min, 59 s | 162,910 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 4.425 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 10.77 mmag (an upper bound).

## Kepler-849 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 46.5 | 0.04049 +0.00236 −0.00231 | 89.93 +0.05 −0.06 | 0.185 +0.157 −0.128 | 136.20 +4.29 −4.76 | 24.227 +0.834 −0.876 | 1639 +197 −182 | ok, 1 window |
| Kepler | 4 | 4 | 2.54 | 0.04127 +0.00041 −0.00024 | 89.91 +0.06 −0.06 | 0.226 +0.131 −0.154 | 137.32 +3.22 −5.45 | 24.044 +0.100 −0.080 | 1703 +34 −20 | ok, 4 windows |

**All missions on one line:** 5 times over 15.1 yr; T0 2455800.095170 ± 0.002550, P 394.62587709 ± 2.2e-3 d; χ²ᵣ 7.453, scatter 5.986 min (median error 2.54 min). Flags: excess scatter.

![O − C of Kepler-849 b](figures/Kepler-849_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 4 transits, TESS 1 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04131 +0.00040 −0.00027, i 89.91 +0.05 −0.05°, P 394.62559942 d (+7.6e-4 −7.1e-4), converged. Each mission alone: Kepler 0.0412734 ± 0.000324, TESS 0.04049 ± 0.00234 (0.33σ apart).

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1320 m/s, mass < 55.47 M Jup (95%), e held. The catalogue: K 22.4 m/s, 0.94 M Jup, e 0.078.

![Kepler-849 b folded, TESS](figures/Kepler-849_b_tess_fold.svg)

![Kepler-849 b folded, Kepler](figures/Kepler-849_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-849 b subtracted; 96,725 points over 1875.84 d, white noise 3332 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.7. Listed: 82.00873 d (24590 ppm, SNR 21.45, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.40206 d | 780700 | 0.578 | 50.74 | 0 |  (0 transits with data) |
| 70.01366 d | 65490 | 0.525 | 34 | 1 | threshold (1 transit with data) |
| 79.29189 d | 58920 | 0.525 | 31.98 | 1 | threshold (1 transit with data) |
| 58.39318 d | 61510 | 0.525 | 31.67 | 1 | threshold (1 transit with data) |
| 65.26293 d | 59220 | 0.525 | 31.51 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-849 b subtracted; 162,301 points over 1437.39 d, white noise 100.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8878744 d | 16.08 | 0.647 | 5.801 | 83 | alias |
| 16.28718 d | 34.51 | 2.81 | 5.698 | 72 | candidate |
| 3.473558 d | 23.5 | 1.16 | 5.642 | 120 | alias |
| 6.104386 d | 17.23 | 3.59 | 5.374 | 202 | alias |
| 4.309661 d | 21.13 | 1.67 | 5.358 | 276 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-849 b subtracted; 259,056 points over 5605.67 d, white noise 103 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.65651 d | 216.1 | 3.01 | 14.81 | 14 | residue (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 37.9; odd/even depths differ by 13.2σ; odd/even depths differ by 13.2σ (26 and 410 ppm): an eclipsing binary at 197.3130 d?) |
| 49.32813 d | 98.33 | 3.32 | 10.28 | 30 | residue (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 22.0; odd/even depths differ by 10.2σ; odd/even depths differ by 9.6σ (201 and 17 ppm): an eclipsing binary at 98.6563 d?) |
| 56.37434 d | 99.12 | 3.33 | 10.06 | 28 | residue (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 24.3) |
| 67.13451 d | 91.16 | 4.94 | 9.978 | 21 | residue (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 18, 21.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (46 and 126 ppm): an eclipsing binary at 134.2690 d?) |
| 91.88092 d | 99.69 | 5.71 | 9.456 | 15 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, 21.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (148 and 45 ppm): an eclipsing binary at 183.7618 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

