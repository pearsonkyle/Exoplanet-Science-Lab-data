# Kepler-153

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48188777 | 4 | 2 min | 62,660 | 2460340 to 2460559 |
| Kepler | kplr010843590 | 18 | 29 min, 59 s | 197,676 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 9.972 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-153 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | 65 | 6.75 | 0.03262 +0.00033 −0.00041 | 88.98 +0.09 −0.08 | 0.658 +0.030 −0.035 | 36.93 +1.29 −1.31 | 3.105 +0.039 −0.035 | 1064 +22 −27 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 65 times over 3.9 yr; T0 2455653.299536 ± 0.000656, P 18.87023460 ± 3.3e-5 d; χ²ᵣ 1.799, scatter 8.701 min (median error 6.75 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2695 ± 4690 ms/yr (ΔBIC 3.58).

![O − C of Kepler-153 b](figures/Kepler-153_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.654 +0.283 −0.238 g/cm³, every a/R★ from it): Rp/R★ 0.03253 +0.00036 −0.00041, i 88.98 +0.08 −0.08°, b 0.653 +0.029 −0.035, a/R★ 36.83 +1.27 −1.13.

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 50360 m/s, mass < 907.4 M Jup (95%), e held.

![Kepler-153 b folded, Kepler](figures/Kepler-153_b_kepler_fold.svg)

## Kepler-153 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.36) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | 29 | 11 | 0.02853 +0.00050 −0.00061 | 89.42 +0.04 −0.05 | 0.691 +0.031 −0.033 | 67.72 +2.25 −2.44 | 4.027 +0.088 −0.082 | 814 +29 −34 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.36; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 29 times over 3.9 yr; T0 2455643.940333 ± 0.001260, P 46.90270979 ± 1.4e-4 d; χ²ᵣ 0.9928, scatter 12.44 min (median error 11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4773 ± 23300 ms/yr (ΔBIC 3.325).

![O − C of Kepler-153 c](figures/Kepler-153_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.654 +0.283 −0.238 g/cm³, every a/R★ from it): Rp/R★ 0.02863 +0.00051 −0.00048, i 89.40 +0.04 −0.04°, b 0.708 +0.029 −0.028, a/R★ 67.58 +2.32 −2.08.

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 46100 m/s, mass < 1299 M Jup (95%), e held.

![Kepler-153 c folded, Kepler](figures/Kepler-153_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-153 b, Kepler-153 c subtracted; 62,287 points over 219.425 d, white noise 9726 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.05271 d | 4910 | 5.75 | 7.857 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 13.57924 d | 3158 | 5.66 | 6.854 | 4 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 15, -3.3σ; another planet's transit or a gap's edge?)) |
| 15.94171 d | 4747 | 1.62 | 6.786 | 5 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 10, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (2347 and 8529 ppm): an eclipsing binary at 31.8834 d?) |
| 9.777163 d | 2362 | 2.99 | 6.408 | 11 | candidate |
| 12.95013 d | 3202 | 2.27 | 6.187 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-153 b, Kepler-153 c subtracted; 197,225 points over 1459.45 d, white noise 245.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.66268 d | 166.5 | 2.7 | 6.977 | 28 | unstable (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 22, 8.8σ; another planet's transit or a gap's edge?)) |
| 32.31075 d | 187.4 | 1.42 | 6.608 | 32 | alias (one transit deviates (epoch 30, 5.6σ; another planet's transit or a gap's edge?)) |
| 5.109799 d | 91.83 | 0.904 | 6.584 | 18 | alias |
| 53.77677 d | 141.4 | 3.7 | 6.475 | 24 | alias |
| 4.271939 d | 50.04 | 2.27 | 6.139 | 292 | alias (one transit deviates (epoch 232, 8.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-153 b, Kepler-153 c subtracted; 259,554 points over 5594.69 d, white noise 248.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.77677 d | 138.8 | 3.8 | 6.459 | 24 | alias |
| 60.5142 d | 144.3 | 3.79 | 6.422 | 24 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 16, 9.3σ; another planet's transit or a gap's edge?)) |
| 52.5575 d | 122.4 | 4.44 | 6.182 | 23 | alias (one transit deviates (epoch 20, 6.5σ; another planet's transit or a gap's edge?)) |
| 54.41318 d | 108.6 | 5.31 | 5.85 | 24 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 18, 9.5σ; another planet's transit or a gap's edge?)) |
| 50.61608 d | 131.6 | 3.29 | 5.752 | 26 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 19, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.1σ (197 and 53 ppm): an eclipsing binary at 101.2322 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

