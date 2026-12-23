# Kepler-418

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377871791 | 4 | 2 min | 73,596 | 2460313 to 2460559 |
| Kepler | kplr003247268 | 18 | 29 min, 59 s | 516,658 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 3.076 d in 1 of 4 sectors (not reliable); 5-95 % range 33.37 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.444 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 2.802 mmag (an upper bound).

## Kepler-418 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 20.5 | 0.11660 +0.00855 −0.00758 | 89.82 +0.13 −0.14 | 0.225 +0.173 −0.165 | 77.33 +4.40 −3.63 | 8.910 +0.535 −0.500 | 13595 +2067 −1709 | ok, 1 window |
| Kepler | 12 | 12 | 1.71 | 0.08249 +0.00064 −0.00049 | 89.87 +0.09 −0.11 | 0.149 +0.121 −0.103 | 67.85 +0.65 −1.61 | 10.099 +0.036 −0.039 | 6805 +106 −81 | ok, 12 windows |

Kepler fit: Short cadence binned to 300 s in 6 windows (the model integrates over the longer exposure).

**All missions on one line:** 13 times over 15.2 yr; T0 2455702.025421 ± 0.000655, P 86.67859452 ± 1.2e-4 d; χ²ᵣ 3.318, scatter 5.804 min (median error 1.71 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -70.54 ± 6070 ms/yr (ΔBIC 2.565).

![O − C of Kepler-418 b](figures/Kepler-418_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 12 transits, TESS 1 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.08238 +0.00040 −0.00032, i 89.87 +0.05 −0.05°, P 86.678561032 d (+6.2e-5 −5.6e-5), converged. Each mission alone: Kepler 0.082495 ± 0.000565, TESS 0.116596 ± 0.00806 (4.22σ apart). The missions' own fits give Rp/R★ 4.22σ apart (Kepler 0.08249, TESS 0.1166): one Rp/R★ for both is then doubtful (another star's light in one aperture, or spots).

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.871 +0.024 −0.030 g/cm³, every a/R★ from it): Rp/R★ 0.08241 +0.00038 −0.00039, i 89.87 +0.07 −0.05°, b 0.161 +0.063 −0.081, a/R★ 70.21 +0.63 −0.80.

**Velocities:** no velocities.

**Long baseline:** 13 times over 15.19 yr (Kepler 12, TESS 1): dP/dt -70.54 ± 6370 ms/yr (ΔBIC 2.565). No flag.

![All published times of Kepler-418 b](figures/Kepler-418_b_baseline.svg)

![Kepler-418 b folded, TESS](figures/Kepler-418_b_tess_fold.svg)

![Kepler-418 b folded, Kepler](figures/Kepler-418_b_kepler_fold.svg)

## Kepler-418 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | 62 | 5.21 | 0.04558 +0.00083 −0.00081 | 87.65 +0.17 −0.16 | 0.844 +0.018 −0.020 | 20.61 +1.05 −0.92 | 2.797 +0.051 −0.053 | 2077 +76 −73 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 25 windows (the model integrates over the longer exposure).

**All missions on one line:** 62 times over 3.9 yr; T0 2455572.016082 ± 0.000473, P 12.21826626 ± 1.4e-5 d; χ²ᵣ 1.098, scatter 7.763 min (median error 5.21 min). No flag.

No period stands out in the O − C.

Period change (not significant): 770.5 ± 2330 ms/yr (ΔBIC 4.007).

![O − C of Kepler-418 c](figures/Kepler-418_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.871 +0.024 −0.030 g/cm³, every a/R★ from it): Rp/R★ 0.04628 +0.00033 −0.00043, i 87.37 +0.03 −0.04°, b 0.872 +0.004 −0.004, a/R★ 19.02 +0.17 −0.22.

**Velocities:** no velocities.

![Kepler-418 c folded, Kepler](figures/Kepler-418_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-418 b, Kepler-418 c subtracted; 73,269 points over 246.345 d, white noise 28540 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.14482 d | 10540 | 1.43 | 5.644 | 8 | unstable |
| 3.95043 d | 7765 | 0.727 | 5.584 | 26 | candidate |
| 3.00979 d | 2828 | 4.17 | 5.454 | 34 | candidate |
| 2.543682 d | 6960 | 0.532 | 5.367 | 41 | candidate |
| 2.002617 d | 6796 | 0.411 | 5.291 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-418 b, Kepler-418 c subtracted; 515,444 points over 1450.04 d, white noise 381.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.61466 d | 578.3 | 1.48 | 8.187 | 11 | unstable (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 11, 10.4σ; another planet's transit or a gap's edge?)) |
| 19.48069 d | 215.3 | 1.58 | 6.23 | 42 | alias |
| 1.246919 d | 78.36 | 0.695 | 6.105 | 270 | alias (one transit deviates (epoch 703, 13.5σ; another planet's transit or a gap's edge?)) |
| 3.895804 d | 88.61 | 1.7 | 6.078 | 213 | candidate |
| 2.992308 d | 122.4 | 0.683 | 6.073 | 113 | alias (one transit deviates (epoch 293, 13.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-418 b, Kepler-418 c subtracted; 588,840 points over 5594.69 d, white noise 410.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.06271 d | 535.4 | 0.62 | 7.124 | 10 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 25, 13.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 4.7σ (965 and 243 ppm): an eclipsing binary at 68.1254 d?) |
| 76.63436 d | 459.8 | 1.63 | 6.884 | 13 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 10.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 3.1σ (727 and 306 ppm): an eclipsing binary at 153.2687 d?) |
| 16.51895 d | 223.2 | 1.27 | 6.223 | 43 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 53, 12.7σ; another planet's transit or a gap's edge?)) |
| 99.49482 d | 341.8 | 2.72 | 6.02 | 10 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 8, 4.9σ; another planet's transit or a gap's edge?)) |
| 5.984672 d | 135.8 | 1.07 | 5.936 | 91 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 146, 14.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

