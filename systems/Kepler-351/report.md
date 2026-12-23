# Kepler-351

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158218178 | 2 | 2 min | 30,006 | 2460480 to 2460533 |
| Kepler | kplr007102316 | 24 | 29 min, 59 s | 576,247 | 2455003 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 88.73 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-351 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 19.1) | — | 0.02831 +0.00204 −0.00125 | 89.33 +0.45 −0.50 | 0.571 +0.208 −0.348 | 49.22 +9.08 −11.08 | 4.914 +0.159 −0.149 | 802 +120 −69 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455700.19479 ± 0.00429, P 37.0549846 ± 0.000387 d, 734 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.036 +0.288 −0.528 g/cm³, every a/R★ from it): Rp/R★ 0.02844 +0.00137 −0.00124, i 89.46 +0.13 −0.20°, b 0.498 +0.127 −0.101, a/R★ 52.87 +2.38 −5.04.

**Velocities:** no velocities.

![Kepler-351 b folded, Kepler](figures/Kepler-351_b_kepler_fold.svg)

## Kepler-351 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.11) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 17 | 17.7 | 0.03691 +0.00224 −0.00152 | 89.53 +0.35 −0.39 | 0.517 +0.228 −0.362 | 63.10 +9.46 −13.49 | 6.251 +0.238 −0.173 | 1362 +171 −110 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.11; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.4 yr; T0 2455647.421182 ± 0.002660, P 57.24894101 ± 4.2e-4 d; χ²ᵣ 0.699, scatter 18.44 min (median error 17.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -37700 ± 76700 ms/yr (ΔBIC 2.591).

![O − C of Kepler-351 c](figures/Kepler-351_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.036 +0.288 −0.528 g/cm³, every a/R★ from it): Rp/R★ 0.03603 +0.00111 −0.00101, i 89.76 +0.16 −0.22°, b 0.292 +0.216 −0.195, a/R★ 70.66 +3.18 −6.73.

**Velocities:** no velocities.

![Kepler-351 c folded, Kepler](figures/Kepler-351_c_kepler_fold.svg)

## Kepler-351 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | folded (SNR 7.89) | — | 0.02291 +0.00203 −0.00166 | 89.75 +0.17 −0.24 | 0.522 +0.253 −0.338 | 119.50 +20.11 −29.35 | 8.006 +0.621 −0.759 | 525 +97 −73 | ok, 9 windows |

Kepler: too shallow to time transit by transit; all 10 transits folded at one period: T0 2455748.61325 ± 0.00874, P 142.5354404 ± 0.00304 d, 534 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.036 +0.288 −0.528 g/cm³, every a/R★ from it): Rp/R★ 0.02239 +0.00159 −0.00157, i 89.84 +0.09 −0.12°, b 0.358 +0.236 −0.210, a/R★ 129.79 +5.86 −12.36.

**Velocities:** no velocities.

![Kepler-351 d folded, Kepler](figures/Kepler-351_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-351 b, Kepler-351 c, Kepler-351 d subtracted; 29,811 points over 53.2488 d, white noise 66710 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.31782 d | 34930 | 2.7 | 6.818 | 3 | candidate (single event: one transit carries 74% of the SNR²) |
| 10.16133 d | 27990 | 2.61 | 6.738 | 5 | alias (single event: one transit carries 69% of the SNR²) |
| 26.71197 d | 50540 | 4.63 | 6.711 | 2 | alias (single event: one transit carries 93% of the SNR²) |
| 3.80116 d | 28090 | 1.02 | 6.684 | 12 | candidate |
| 13.57565 d | 41260 | 3.7 | 6.678 | 3 | candidate (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-351 b, Kepler-351 c, Kepler-351 d subtracted; 574,757 points over 1421.21 d, white noise 736.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.89091 d | 524.8 | 2.51 | 7.121 | 19 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 14.0) |
| 60.85936 d | 542.1 | 2.8 | 6.886 | 16 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 13.0σ; another planet's transit or a gap's edge?)) |
| 67.22183 d | 548.2 | 2.45 | 6.739 | 17 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 13.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.8σ (216 and 842 ppm): an eclipsing binary at 134.4437 d?) |
| 58.2312 d | 430.5 | 2.75 | 6.271 | 21 | residue (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 13.5σ; another planet's transit or a gap's edge?)) |
| 34.33884 d | 434.7 | 1.47 | 6.254 | 38 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 10.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-351 b, Kepler-351 c, Kepler-351 d subtracted; 604,568 points over 5530.37 d, white noise 756.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.89094 d | 508.4 | 2.73 | 7.159 | 20 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 13.6) |
| 60.85783 d | 695.7 | 1.78 | 7.036 | 17 | unstable (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 10.3σ; another planet's transit or a gap's edge?)) |
| 85.84504 d | 649.7 | 2.45 | 7.004 | 14 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 12.7σ; another planet's transit or a gap's edge?)) |
| 92.25873 d | 666.4 | 2.41 | 6.986 | 13 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (333 and 1069 ppm): an eclipsing binary at 184.5175 d?) |
| 67.22228 d | 562.3 | 2.45 | 6.897 | 17 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.7σ (245 and 849 ppm): an eclipsing binary at 134.4446 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

