# WASP-119

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 388104525 | 28 | 2 min | 456,713 | 2458325 to 2460988 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 28 sectors; 5-95 % range 2.619 ppt. ZTF: none (south of its sky, or too bright).

## WASP-119 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 258 | 255 | 0.887 | 0.11243 +0.00044 −0.00039 | 89.16 +0.55 −0.62 | 0.107 +0.077 −0.070 | 7.35 +0.04 −0.07 | 2.886 +0.008 −0.007 | 12640 +99 −88 | ok, 85 windows |

TESS fit: 85 of 255 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 255 times over 7.3 yr; T0 2459727.300008 ± 0.000039, P 2.49980441 ± 1.1e-7 d; χ²ᵣ 1.012, scatter 0.9508 min (median error 0.887 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4.475 ± 9.57 ms/yr (ΔBIC 5.32).

![O − C of WASP-119 b](figures/WASP-119_b_oc.svg)

**Transits and velocities in one fit** (22 velocities: CORALIE07 CORALIE · DRS 3.3.12, 18; CORALIE14 CORALIE · DRS 3.3.12, 4; left out as too coarse for this planet: Gaia RVS): K 156.80 +16.80 −16.40 m/s, mass 1.0620 +0.1230 −0.1214 M Jup (337.5 M⊕), e 0.038 +0.039 −0.026 (consistent with zero: under 0.108 at 95%). The catalogue: K 181 m/s, 1.23 M Jup, e 0.058.

![WASP-119 b folded, TESS](figures/WASP-119_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** WASP-119 b subtracted; 454,753 points over 2662.95 d, white noise 2332 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.499823 d | 144.8 | 5.02 | 10.33 | 262 | residue (inconsistent depths: χ²/dof 2.8) |
| 68.4201 d | 790.6 | 2.61 | 8.255 | 12 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 26, 8.8σ; another planet's transit or a gap's edge?)) |
| 79.89271 d | 1019 | 3.11 | 7.831 | 6 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 22, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (288 and 1532 ppm): an eclipsing binary at 159.7854 d?) |
| 87.5965 d | 901.6 | 3.79 | 7.667 | 5 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 20, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.9σ (450 and 1625 ppm): an eclipsing binary at 175.1930 d?) |
| 64.73186 d | 715.1 | 3.18 | 7.341 | 10 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 15.8) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

