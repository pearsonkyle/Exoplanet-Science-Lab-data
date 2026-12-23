# Kepler-44

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239277658 | 7 | 2 min | 126,291 | 2459420 to 2460559 |
| Kepler | kplr009305831 | 17 | 29 min, 59 s | 479,404 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 20.94 ppt. ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-44 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | folded (SNR 13.8) | — | 0.07918 +0.00339 −0.00327 | 84.20 +0.66 −0.69 | 0.686 +0.045 −0.054 | 6.76 +0.35 −0.33 | 3.081 +0.096 −0.098 | 6269 +548 −507 | ok, 56 windows |
| Kepler | 327 | 325 | 1.51 | 0.08144 +0.00040 −0.00041 | 84.30 +0.20 −0.19 | 0.670 +0.012 −0.014 | 6.75 +0.10 −0.09 | 3.145 +0.011 −0.012 | 6633 +65 −67 | ok, 325 windows |

TESS: too shallow to time transit by transit; all 62 transits folded at one period: T0 2459989.07208 ± 0.00234, P 3.2467615 ± 0.0000231 d, 6070 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 46 windows (the model integrates over the longer exposure).

**All missions on one line:** 325 times over 4.0 yr; T0 2455755.334984 ± 0.000059, P 3.24673178 ± 4.8e-7 d; χ²ᵣ 1.151, scatter 1.695 min (median error 1.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): -75.12 ± 76.1 ms/yr (ΔBIC 4.664).

![O − C of Kepler-44 b](figures/Kepler-44_b_oc.svg)

**Transits and velocities in one fit** (7 velocities: SOPHIE · Bonomo 2011, 7): K 125.00 +13.40 −14.70 m/s, mass 0.9580 +0.1150 −0.1123 M Jup (304.5 M⊕), e held. The catalogue: K 125 m/s, 1 M Jup, e 0.066.

![Kepler-44 b folded, TESS](figures/Kepler-44_b_tess_fold.svg)

![Kepler-44 b folded, Kepler](figures/Kepler-44_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-44 b, TOI-7165.01 subtracted; 125,784 points over 1139.22 d, white noise 23120 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.74921 d | 21350 | 2.49 | 7.525 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 57.76367 d | 6801 | 7.42 | 7.255 | 4 | candidate |
| 62.78822 d | 15290 | 3.21 | 6.765 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 21.85042 d | 6654 | 2.84 | 6.002 | 8 | alias (one transit deviates (epoch 40, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (2506 and 9837 ppm): an eclipsing binary at 43.7008 d?) |
| 5.08002 d | 4772 | 1.02 | 5.39 | 32 | candidate (one transit deviates (epoch 175, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-44 b, TOI-7165.01 subtracted; 478,416 points over 1459.45 d, white noise 386.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.246743 d | 156.8 | 1.63 | 14.05 | 380 | residue (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.052, 53% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 0.6966213 d | 25.2 | 9.38 | 11.68 | 1824 | alias |
| 6.493419 d | 92.27 | 5.87 | 10.99 | 190 | residue (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.496, 74% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 1.623356 d | 84.97 | 1.64 | 10.78 | 762 | residue (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 8.7σ; odd/even depths differ by 8.4σ (155 and 22 ppm): an eclipsing binary at 3.2467 d?) |
| 1.082244 d | 65.26 | 1.87 | 10.78 | 1149 | residue (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-44 b, TOI-7165.01 subtracted; 604,394 points over 5594.7 d, white noise 399.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.246852 d | 212.4 | 1.9 | 20.24 | 442 | residue (inconsistent depths: χ²/dof 13.4) |
| 6.493676 d | 223.8 | 2.05 | 15.54 | 217 | residue (inconsistent depths: χ²/dof 12.7; secondary eclipse at phase 0.503, 74% of the transit's depth (SNR 11.7): a companion that bright is a star (eclipsing binary)) |
| 1.623482 d | 124.8 | 1.51 | 14.92 | 857 | residue (inconsistent depths: χ²/dof 7.3; odd/even depths differ by 12.9σ; odd/even depths differ by 13.2σ (235 and 14 ppm): an eclipsing binary at 3.2470 d?) |
| 51.94926 d | 631.4 | 1.87 | 14.54 | 28 | threshold (inconsistent depths: χ²/dof 32.5; odd/even depths differ by 3.1σ; secondary eclipse at phase 0.063, 61% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 9.740527 d | 249.4 | 1.92 | 13.77 | 147 | residue (inconsistent depths: χ²/dof 15.1; secondary eclipse at phase 0.666, 74% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

