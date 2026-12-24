# TOI-2202

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 358107516 | 23 | 30 min, 2 min | 283,557 | 2458325 to 2460933 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 18 sectors; 5-95 % range 5.274 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2202 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | 42 | 1.38 | 0.12869 +0.00082 −0.00091 | 89.13 +0.11 −0.10 | 0.397 +0.037 −0.045 | 25.86 +0.45 −0.43 | 3.765 +0.017 −0.019 | 16561 +213 −233 | ok, 42 windows |

**All missions on one line:** 42 times over 7.1 yr; T0 2459899.636555 ± 0.006520, P 11.91323815 ± 9.1e-5 d; χ²ᵣ 1727, scatter 62.79 min (median error 1.38 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 372.7 d, half-amplitude 75.69 ± 0.308 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.23e-16 (near the sampling: an alias is possible).

![O − C of TOI-2202 b](figures/TOI-2202_b_oc.svg)

**Transits and velocities in one fit** (21 velocities: HARPS post-2015, 21; left out as too coarse for this planet: Gaia RVS): K 92.09 +14.41 −12.27 m/s, mass 0.9246 +0.1314 −0.1305 M Jup (293.9 M⊕), e 0.051 +0.044 −0.036 (consistent with zero: under 0.122 at 95%). The catalogue: K 90.7 m/s, 0.904 M Jup, e 0.022.

![TOI-2202 b folded, TESS](figures/TOI-2202_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2202 b subtracted; 282,220 points over 2607.95 d, white noise 3662 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.39887 d | 7608 | 3.19 | 30.14 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 36, 31.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.6σ; odd/even depths differ by 17.9σ (636 and 10543 ppm): an eclipsing binary at 138.7977 d?) |
| 70.67155 d | 6557 | 3 | 27.69 | 6 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 36, 34.9σ; another planet's transit or a gap's edge?)) |
| 77.73197 d | 6602 | 3.1 | 27.33 | 4 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 32, 34.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 41.3σ; odd/even depths differ by 41.6σ (233 and 22234 ppm): an eclipsing binary at 155.4639 d?) |
| 61.94342 d | 4855 | 3.07 | 26.91 | 7 | residue (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 328.1; odd/even depths differ by 8.1σ; odd/even depths differ by 6.5σ (6029 and 3618 ppm): an eclipsing binary at 123.8868 d?; odd/even transits offset by 83.5 min (23.9σ): an eccentric eclipsing binary at 123.8868 d?) |
| 95.38228 d | 6378 | 3.06 | 26.79 | 4 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 26, 35.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.3σ; odd/even depths differ by 25.3σ (238 and 12271 ppm): an eclipsing binary at 190.7646 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

