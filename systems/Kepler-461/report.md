# Kepler-461

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63206513 | 9 | 30 min, 10 min, 2 min | 69,307 | 2458683 to 2460533 |
| Kepler | kplr009527334 | 22 | 29 min, 59 s | 479,403 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 9.174 d in 1 of 3 sectors (not reliable); 5-95 % range 12.17 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.599 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-461 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 4.66) | — | — | — | — | — | — | — | not run |
| Kepler | 140 | 127 | 7.89 | 0.02977 +0.00034 −0.00033 | 86.49 +0.19 −0.17 | 0.803 +0.015 −0.018 | 13.12 +0.47 −0.40 | 3.129 +0.037 −0.030 | 886 +21 −19 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.66; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 127 times over 4.0 yr; T0 2455649.152919 ± 0.000676, P 8.31379090 ± 1.4e-5 d; χ²ᵣ 3.347, scatter 34.34 min (median error 7.89 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -4571 ± 2390 ms/yr (ΔBIC -7.434).

![O − C of Kepler-461 b](figures/Kepler-461_b_oc.svg)

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 13640 m/s, mass < 145.7 M Jup (95%), e held.

![Kepler-461 b folded, Kepler](figures/Kepler-461_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-461 b subtracted; 68,909 points over 1849.77 d, white noise 5160 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.59762 d | 76350 | 0.526 | 19.9 | 0 | threshold (0 transits with data) |
| 51.55339 d | 94380 | 0.434 | 19.7 | 0 |  (0 transits with data) |
| 92.42339 d | 89060 | 0.429 | 19.51 | 0 | alias (0 transits with data) |
| 61.61559 d | 89060 | 0.429 | 19.51 | 0 | alias (0 transits with data) |
| 82.03439 d | 47430 | 0.254 | 16.62 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-461 b subtracted; 478,191 points over 1459.45 d, white noise 140.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.9. Listed: 95.64942 d (476.2 ppm, SNR 15.34, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.44999 d | 773 | 2.4 | 20.24 | 12 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 86.9; odd/even depths differ by 9.3σ; odd/even depths differ by 9.5σ (1176 and 448 ppm): an eclipsing binary at 182.9000 d?; secondary eclipse at phase 0.818, 68% of the transit's depth (SNR 13.7): a companion that bright is a star (eclipsing binary)) |
| 41.56857 d | 476.8 | 2.27 | 18.73 | 28 | residue (inconsistent depths: χ²/dof 73.9; secondary eclipse at phase 0.600, 63% of the transit's depth (SNR 12.5): a companion that bright is a star (eclipsing binary)) |
| 16.62736 d | 276.4 | 1.73 | 16.43 | 72 | residue (inconsistent depths: χ²/dof 45.6; odd/even depths differ by 5.2σ; odd/even depths differ by 4.5σ (358 and 208 ppm): an eclipsing binary at 33.2547 d?; odd/even transits offset by 17.7 min (3.1σ): an eccentric eclipsing binary at 33.2547 d?) |
| 8.313838 d | 186.8 | 1.99 | 16.31 | 145 | residue (inconsistent depths: χ²/dof 38.6; odd/even depths differ by 5.9σ; odd/even depths differ by 6.1σ (255 and 116 ppm): an eclipsing binary at 16.6277 d?) |
| 95.64942 d | 476.2 | 4.4 | 15.34 | 13 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 45.2; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (595 and 387 ppm): an eclipsing binary at 191.2988 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-461 b subtracted; 547,285 points over 5568.63 d, white noise 144 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.44964 d | 689.7 | 2.4 | 20.13 | 15 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 71.4; odd/even depths differ by 10.8σ; odd/even depths differ by 11.0σ (1120 and 358 ppm): an eclipsing binary at 182.8993 d?; secondary eclipse at phase 0.818, 64% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 95.64714 d | 458.6 | 4.4 | 17.14 | 15 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 51.2; odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (592 and 354 ppm): an eclipsing binary at 191.2943 d?) |
| 99.81504 d | 414 | 6.25 | 16.95 | 18 | residue (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 54.3; odd/even depths differ by 3.0σ; odd/even transits offset by 204.8 min (15.1σ): an eccentric eclipsing binary at 199.6301 d?; secondary eclipse at phase 0.252, 61% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 93.52187 d | 468.6 | 3.7 | 16.62 | 17 | residue (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 75.1; odd/even depths differ by 17.0σ; odd/even depths differ by 15.7σ (900 and 3 ppm): an eclipsing binary at 187.0437 d?) |
| 77.60218 d | 382.5 | 4.49 | 14.82 | 17 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 78.0; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (463 and 299 ppm): an eclipsing binary at 155.2044 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

