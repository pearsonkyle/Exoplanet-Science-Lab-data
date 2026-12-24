# HD 207897

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 264678534 | 16 | 2 min | 255,705 | 2458791 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 16 sectors; 5-95 % range 0.3603 ppt. ZTF: none (south of its sky, or too bright).

## HD 207897 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 2.12 | 0.02891 +0.00024 −0.00024 | 88.84 +0.08 −0.08 | 0.667 +0.027 −0.027 | 33.03 +1.07 −1.02 | 2.933 +0.017 −0.016 | 836 +14 −14 | ok, 22 windows |

**All missions on one line:** 22 times over 5.1 yr; T0 2459703.788629 ± 0.000662, P 16.20166225 ± 1.6e-5 d; χ²ᵣ 4.458, scatter 4.409 min (median error 2.12 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 924.87 d, half-amplitude 6.468 ± 0.827 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000663.

![O − C of HD 207897 b](figures/HD_207897_b_oc.svg)

**Transits and velocities in one fit** (6 velocities: HIRES pre-2004, 3; HIRES post-2004, 3; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 6.241 m/s, mass < 0.06784 M Jup (95%), e held. The catalogue: K 4.26 m/s, 0.04656601 M Jup, e 0.

![HD 207897 b folded, TESS](figures/HD_207897_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 207897 b subtracted; 254,461 points over 1872.13 d, white noise 332.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.88476 d | 184.3 | 3.57 | 6.793 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 95.62174 d | 139.3 | 2.77 | 6.547 | 5 | candidate |
| 74.85861 d | 105.8 | 4.21 | 6.508 | 5 | candidate |
| 83.66696 d | 179.4 | 2.33 | 6.494 | 3 | alias (single event: one transit carries 50% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (239 and 59 ppm): an eclipsing binary at 167.3339 d?) |
| 69.95867 d | 232 | 1.3 | 6.252 | 3 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

