# Kepler-551

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350812580 | 10 | 2 min | 166,766 | 2459391 to 2460559 |
| Kepler | kplr010717241 | 15 | 29 min, 59 s | 88,969 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 12.8 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 8.367 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-551 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | 83 | 5.64 | 0.03818 +0.00061 −0.00072 | 89.03 +0.14 −0.13 | 0.528 +0.051 −0.062 | 31.12 +1.13 −1.15 | 2.715 +0.039 −0.035 | 1457 +47 −54 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 83 times over 4.0 yr; T0 2455668.358078 ± 0.000485, P 12.37646955 ± 1.4e-5 d; χ²ᵣ 1.352, scatter 6.594 min (median error 5.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): -547.9 ± 2350 ms/yr (ΔBIC 4.346).

![O − C of Kepler-551 b](figures/Kepler-551_b_oc.svg)

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 39260 m/s, mass < 471 M Jup (95%), e held.

![Kepler-551 b folded, Kepler](figures/Kepler-551_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-551 b subtracted; 166,041 points over 1168.55 d, white noise 13210 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.7065 d | 11090 | 3.66 | 11.56 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 3.9σ; another planet's transit or a gap's edge?)) |
| 91.76293 d | 10830 | 4.34 | 11.38 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, -3.9σ; another planet's transit or a gap's edge?)) |
| 99.71686 d | 11610 | 3.66 | 11.24 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (5198 and 16480 ppm): an eclipsing binary at 199.4337 d?) |
| 78.59434 d | 11310 | 3.66 | 10.75 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 4, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (16480 and 3887 ppm): an eclipsing binary at 157.1887 d?) |
| 86.52124 d | 13700 | 2.03 | 9.733 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 4, -2.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-551 b subtracted; 88,600 points over 1459.46 d, white noise 312.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.340205 d | 182.6 | 1.64 | 9.949 | 110 | threshold |
| 71.03474 d | 514.1 | 1 | 8.742 | 1 | threshold (1 transit with data; odd/even depths differ by 3.4σ (301 and 703 ppm): an eclipsing binary at 142.0695 d?) |
| 86.24577 d | 619.4 | 0.868 | 8.222 | 1 | threshold (1 transit with data) |
| 58.01755 d | 411.6 | 1.18 | 7.79 | 11 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 25, 12.3σ; another planet's transit or a gap's edge?)) |
| 18.68116 d | 166.6 | 2.34 | 7.658 | 56 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-551 b subtracted; 254,674 points over 5594.69 d, white noise 324.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.03472 d | 527.9 | 1 | 8.817 | 6 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 6, -7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ (294 and 737 ppm): an eclipsing binary at 142.0694 d?) |
| 86.14625 d | 797.4 | 0.5 | 7.536 | 4 | alias (single event: one transit carries 97% of the SNR²; odd/even depths differ by 4.5σ (300 and 1295 ppm): an eclipsing binary at 172.2925 d?) |
| 40.33171 d | 471.8 | 0.562 | 7.501 | 7 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 138, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.7σ (234 and 702 ppm): an eclipsing binary at 80.6634 d?) |
| 47.35625 d | 460.8 | 0.711 | 7.376 | 6 | alias (single event: one transit carries 92% of the SNR²; odd/even depths differ by 3.8σ) |
| 59.69209 d | 518.5 | 0.717 | 7.198 | 6 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 93, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 5.1σ (168 and 912 ppm): an eclipsing binary at 119.3842 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

