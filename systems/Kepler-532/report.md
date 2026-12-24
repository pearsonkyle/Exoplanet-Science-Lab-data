# Kepler-532

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 264507945 | 10 | 30 min, 2 min, 3 min | 141,817 | 2458683 to 2460584 |
| Kepler | kplr011100383 | 16 | 29 min, 59 s | 172,326 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 7.389 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 7.411 mmag (an upper bound). ZTF r: 21.32 d in 1 of 10 seasons (not reliable), rms beyond its errors 5.762 mmag (an upper bound).

## Kepler-532 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 4.97) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | 76 | 6.42 | 0.03037 +0.00040 −0.00042 | 88.64 +0.10 −0.09 | 0.687 +0.026 −0.031 | 28.84 +1.02 −0.88 | 2.629 +0.038 −0.037 | 922 +25 −25 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.97; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 76 times over 4.0 yr; T0 2455637.106455 ± 0.000610, P 12.92490213 ± 2.0e-5 d; χ²ᵣ 1.743, scatter 12.74 min (median error 6.42 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2523 ± 3290 ms/yr (ΔBIC 3.306).

![O − C of Kepler-532 b](figures/Kepler-532_b_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 4466 m/s, mass < 49.29 M Jup (95%), e held.

![Kepler-532 b folded, Kepler](figures/Kepler-532_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-532 b subtracted; 141,242 points over 1900.97 d, white noise 7069 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.27168 d | 6136 | 1.02 | 6.274 | 3 | candidate |
| 93.41164 d | 4900 | 2.54 | 5.978 | 2 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.6σ (4058 and 15008 ppm): an eclipsing binary at 186.8233 d?) |
| 68.28983 d | 2750 | 3.01 | 5.659 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 21.36492 d | 1761 | 1.77 | 4.879 | 12 | candidate |
| 13.28228 d | 1665 | 1.24 | 4.715 | 17 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-532 b subtracted; 171,836 points over 1470.42 d, white noise 167.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.24542 d | 225.6 | 5.72 | 14.52 | 16 | threshold (inconsistent depths: χ²/dof 74.2) |
| 76.44797 d | 271.8 | 4.63 | 13.61 | 13 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 57.0) |
| 40.3518 d | 170.8 | 4.75 | 12.33 | 24 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 48.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (230 and 144 ppm): an eclipsing binary at 80.7036 d?; odd/even transits offset by -105.1 min (4.9σ): an eccentric eclipsing binary at 80.7036 d?) |
| 69.83672 d | 254.9 | 2.9 | 11.61 | 16 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 50.8; secondary eclipse at phase 0.500, 66% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 27.55304 d | 106 | 7.14 | 11.43 | 35 | alias (inconsistent depths: χ²/dof 34.6; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (163 and 52 ppm): an eclipsing binary at 55.1061 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-532 b subtracted; 313,127 points over 5630.8 d, white noise 174.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.38237 d | 295.4 | 5.19 | 20.57 | 23 | alias (inconsistent depths: χ²/dof 69.7; odd/even depths differ by 15.2σ; odd/even depths differ by 15.2σ (492 and 54 ppm): an eclipsing binary at 104.7647 d?) |
| 90.43976 d | 242.7 | 7.33 | 16.32 | 14 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 66.1; odd/even depths differ by 13.6σ; odd/even depths differ by 13.6σ (508 and 88 ppm): an eclipsing binary at 180.8795 d?; secondary eclipse at phase 0.284, 90% of the transit's depth (SNR 15.3): a companion that bright is a star (eclipsing binary)) |
| 55.24402 d | 295.9 | 3.41 | 15.78 | 22 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 52.4) |
| 76.44882 d | 273.9 | 4.63 | 15 | 16 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 54.1) |
| 40.35134 d | 180.9 | 4.31 | 13.51 | 31 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 42.9; odd/even depths differ by 3.1σ (240 and 158 ppm): an eclipsing binary at 80.7027 d?; odd/even transits offset by -80.0 min (6.6σ): an eccentric eclipsing binary at 80.7027 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

