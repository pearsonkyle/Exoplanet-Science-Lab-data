# Kepler-92

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121943724 | 10 | 30 min, 2 min | 164,884 | 2458683 to 2460559 |
| Kepler | kplr006196457 | 23 | 29 min, 59 s | 433,421 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 2.167 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-92 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 5.45) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | 87 | 5.27 | 0.01952 +0.00019 −0.00020 | 87.73 +0.25 −0.25 | 0.578 +0.040 −0.046 | 14.61 +0.54 −0.53 | 6.047 +0.027 −0.026 | 381 +7 −8 | ok, not converged, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.45; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 87 times over 4.0 yr; T0 2455672.223091 ± 0.000392, P 13.74883737 ± 1.4e-5 d; χ²ᵣ 1.151, scatter 5.975 min (median error 5.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3053 ± 2230 ms/yr (ΔBIC 2.306).

![O − C of Kepler-92 b](figures/Kepler-92_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.312 +0.026 −0.029 g/cm³, every a/R★ from it): Rp/R★ 0.01943 +0.00021 −0.00020, i 87.72 +0.19 −0.22°, b 0.582 +0.035 −0.036, a/R★ 14.61 +0.40 −0.47.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 901.8 m/s, mass < 12.14 M Jup (95%), e held. The catalogue: K 4.35588 m/s, 0.202 M Jup, e 0.17.

![Kepler-92 b folded, Kepler](figures/Kepler-92_b_kepler_fold.svg)

## Kepler-92 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | 44 | 13.9 | 0.01332 +0.00019 −0.00019 | 89.23 +0.42 −0.31 | 0.310 +0.106 −0.166 | 23.06 +0.91 −0.98 | 8.543 +0.062 −0.052 | 177 +5 −5 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 9 windows (the model integrates over the longer exposure).

**All missions on one line:** 44 times over 4.0 yr; T0 2455622.292583 ± 0.001850, P 26.72315856 ± 1.3e-4 d; χ²ᵣ 2.084, scatter 37.5 min (median error 13.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6094 ± 19600 ms/yr (ΔBIC 3.582).

![O − C of Kepler-92 c](figures/Kepler-92_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.312 +0.026 −0.029 g/cm³, every a/R★ from it): Rp/R★ 0.01280 +0.00026 −0.00025, i 89.12 +0.25 −0.23°, b 0.348 +0.077 −0.093, a/R★ 22.75 +0.62 −0.73.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 818.6 m/s, mass < 13.87 M Jup (95%), e held. The catalogue: K 2.29242 m/s, 0.019 M Jup, e 0.04.

![Kepler-92 c folded, Kepler](figures/Kepler-92_c_kepler_fold.svg)

## Kepler-92 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | 18 | 18 | 0.01167 +0.00023 −0.00024 | 89.54 +0.29 −0.22 | 0.277 +0.116 −0.173 | 34.46 +1.06 −1.40 | 10.639 +0.153 −0.132 | 136 +6 −6 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 5 windows (the model integrates over the longer exposure).

**All missions on one line:** 18 times over 3.6 yr; T0 2455806.360980 ± 0.004310, P 49.35666817 ± 5.6e-4 d; χ²ᵣ 2.624, scatter 35.11 min (median error 18 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -84480 ± 99900 ms/yr (ΔBIC 1.014).

![O − C of Kepler-92 d](figures/Kepler-92_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.312 +0.026 −0.029 g/cm³, every a/R★ from it): Rp/R★ 0.01156 +0.00026 −0.00027, i 89.68 +0.22 −0.24°, b 0.191 +0.137 −0.129, a/R★ 34.25 +0.94 −1.09.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 985.5 m/s, mass < 19.54 M Jup (95%), e held. The catalogue: K 1.74572 m/s, 0.0373364 M Jup, e 0.07.

![Kepler-92 d folded, Kepler](figures/Kepler-92_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-92 b, Kepler-92 c, Kepler-92 d subtracted; 164,189 points over 1875.82 d, white noise 2377 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.05448 d | 1383 | 1.94 | 7.664 | 4 | unstable |
| 88.21245 d | 1810 | 1.76 | 7.038 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 58.74454 d | 639 | 8.75 | 6.951 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 78.17646 d | 1145 | 4.47 | 6.904 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 96.24461 d | 895 | 6.21 | 6.68 | 3 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-92 b, Kepler-92 c, Kepler-92 d subtracted; 432,061 points over 1470.43 d, white noise 67.14 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.7526 d | 491.7 | 0.855 | 26.99 | 4 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 52.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.0σ; odd/even depths differ by 20.9σ (118 and 879 ppm): an eclipsing binary at 177.5052 d?) |
| 62.04476 d | 399.9 | 0.907 | 24.97 | 3 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 23, 46.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.0σ; odd/even depths differ by 17.1σ (591 and 72 ppm): an eclipsing binary at 124.0895 d?) |
| 77.65291 d | 382.4 | 0.886 | 24.31 | 4 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 52.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.5σ; odd/even depths differ by 22.4σ (62 and 768 ppm): an eclipsing binary at 155.3058 d?) |
| 44.92903 d | 319.3 | 0.517 | 21.12 | 6 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 32, 64.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.3σ; odd/even depths differ by 18.4σ (53 and 626 ppm): an eclipsing binary at 89.8581 d?) |
| 36.43928 d | 267.1 | 0.531 | 19.32 | 8 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 40, 67.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.9σ; odd/even depths differ by 15.1σ (49 and 477 ppm): an eclipsing binary at 72.8786 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-92 b, Kepler-92 c, Kepler-92 d subtracted; 596,435 points over 5605.67 d, white noise 69.65 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.4815 d | 597.2 | 0.74 | 28.59 | 5 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 49.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.2σ; odd/even depths differ by 17.9σ (25 and 826 ppm): an eclipsing binary at 196.9630 d?) |
| 86.64161 d | 510.1 | 0.919 | 28.3 | 6 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 50.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.5σ; odd/even depths differ by 24.6σ (38 and 917 ppm): an eclipsing binary at 173.2832 d?) |
| 88.74869 d | 508.5 | 0.715 | 27.2 | 6 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 16, 54.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.1σ; odd/even depths differ by 18.5σ (149 and 841 ppm): an eclipsing binary at 177.4974 d?; odd/even transits offset by -13.4 min (3.0σ): an eccentric eclipsing binary at 177.4974 d?) |
| 62.04596 d | 440.9 | 0.823 | 27.1 | 7 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 23, 47.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.2σ; odd/even depths differ by 20.8σ (750 and 85 ppm): an eclipsing binary at 124.0919 d?) |
| 93.23935 d | 506.5 | 0.727 | 26.96 | 8 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 54.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.9σ; odd/even depths differ by 28.7σ (1173 and 71 ppm): an eclipsing binary at 186.4787 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

