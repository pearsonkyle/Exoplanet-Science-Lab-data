# Kepler-539

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171510762 | 8 | 30 min, 2 min | 112,679 | 2458683 to 2460559 |
| Kepler | kplr006471021 | 20 | 29 min, 59 s | 474,200 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 11.59 d in 1 of 6 sectors (not reliable); over 10 d on a star of V 12.4: PDC may have taken part of it out; 5-95 % range 8.82 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-539 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 10 | 1.56 | 0.08157 +0.00042 −0.00039 | 89.88 +0.05 −0.03 | 0.234 +0.063 −0.098 | 112.57 +2.02 −1.95 | 9.007 +0.026 −0.026 | 6654 +69 −63 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.8 yr; T0 2455840.124469 ± 0.001870, P 125.62920866 ± 5.6e-4 d; χ²ᵣ 95.73, scatter 13.73 min (median error 1.56 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 61840 ± 107000 ms/yr (ΔBIC -29.45).

![O − C of Kepler-539 b](figures/Kepler-539_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 20.1 m/s, mass < 0.4055 M Jup (95%), e held. The catalogue: K 132.3 m/s, 0.97 M Jup, e 0.39.

![Kepler-539 b folded, Kepler](figures/Kepler-539_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-539 b subtracted; 112,264 points over 1875.84 d, white noise 4157 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.45279 d | 71990 | 2.31 | 34.21 | 1 |  (1 transit with data; odd/even depths differ by 25.3σ (10169 and 73226 ppm): an eclipsing binary at 188.9056 d?) |
| 0.5944559 d | 1869 | 1.78 | 28.85 | 345 | threshold (inconsistent depths: χ²/dof 4.0; secondary eclipse at phase 0.479, 81% of the transit's depth (SNR 23.4): a companion that bright is a star (eclipsing binary)) |
| 0.8916827 d | 1800 | 1.87 | 24 | 228 | threshold (inconsistent depths: χ²/dof 5.8; secondary eclipse at phase 0.335, 93% of the transit's depth (SNR 22.2): a companion that bright is a star (eclipsing binary)) |
| 0.7430741 d | 1917 | 1.62 | 23.75 | 271 | threshold (inconsistent depths: χ²/dof 6.1; secondary eclipse at phase 0.379, 83% of the transit's depth (SNR 19.9): a companion that bright is a star (eclipsing binary)) |
| 1.486725 d | 1968 | 1.95 | 21 | 137 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 11.4; secondary eclipse at phase 0.300, 76% of the transit's depth (SNR 16.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-539 b subtracted; 472,246 points over 1470.42 d, white noise 91.61 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.68. Listed: 41.02736 d (131.8 ppm, SNR 10.69, 25 transits); 15.85279 d (83.99 ppm, SNR 9.778, 65 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.77445 d | 299.6 | 3.65 | 16.34 | 14 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 71.0; odd/even depths differ by 4.2σ; odd/even depths differ by 3.6σ (373 and 240 ppm): an eclipsing binary at 167.5489 d?; odd/even transits offset by -47.0 min (7.2σ): an eccentric eclipsing binary at 167.5489 d?) |
| 73.73772 d | 300.4 | 3.62 | 15.22 | 12 | residue (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 70.5; odd/even depths differ by 9.1σ; odd/even depths differ by 9.2σ (153 and 522 ppm): an eclipsing binary at 147.4754 d?) |
| 94.24181 d | 297.1 | 3.8 | 14.42 | 11 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 95.4; odd/even depths differ by 10.8σ; odd/even depths differ by 10.4σ (28 and 471 ppm): an eclipsing binary at 188.4836 d?) |
| 92.84497 d | 268.1 | 3.48 | 14.05 | 13 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 76.7) |
| 75.39334 d | 278.9 | 3.52 | 14.05 | 12 | residue (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 89.6; odd/even depths differ by 15.9σ; odd/even depths differ by 15.3σ (8 and 614 ppm): an eclipsing binary at 150.7867 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-539 b subtracted; 584,624 points over 5605.67 d, white noise 103.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.77649 d | 294 | 3.65 | 16.39 | 17 | residue (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 56.0; odd/even depths differ by 5.1σ; odd/even depths differ by 3.9σ (383 and 246 ppm): an eclipsing binary at 167.5530 d?; odd/even transits offset by -71.0 min (12.1σ): an eccentric eclipsing binary at 167.5530 d?) |
| 73.74069 d | 301 | 3.5 | 15.44 | 14 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 63.2; odd/even depths differ by 9.1σ; odd/even depths differ by 9.1σ (158 and 521 ppm): an eclipsing binary at 147.4814 d?) |
| 94.24144 d | 305.7 | 3.61 | 15.01 | 14 | residue (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 78.4; odd/even depths differ by 11.4σ; odd/even depths differ by 10.8σ (30 and 486 ppm): an eclipsing binary at 188.4829 d?) |
| 92.8447 d | 270.6 | 3.48 | 14.5 | 17 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 59.7) |
| 75.39327 d | 277.4 | 3.52 | 14.3 | 16 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 68.2; odd/even depths differ by 16.2σ; odd/even depths differ by 15.6σ (9 and 610 ppm): an eclipsing binary at 150.7865 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

