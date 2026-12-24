# Kepler-310

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158840828 | 5 | 2 min | 78,855 | 2460313 to 2460559 |
| Kepler | kplr010004738 | 21 | 29 min, 59 s | 472,086 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 14.55 ppt. ZTF r: no period in 10 seasons, rms beyond its errors 2.719 mmag (an upper bound).

## Kepler-310 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | folded (SNR 12.8) | — | 0.01366 +0.00065 −0.00056 | 88.37 +0.13 −0.11 | 0.796 +0.027 −0.033 | 27.95 +1.22 −1.10 | 2.398 +0.087 −0.106 | 187 +18 −15 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 92 transits folded at one period: T0 2455691.82690 ± 0.00213, P 13.9306989 ± 0.0000706 d, 150 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.312 +0.270 −0.303 g/cm³, every a/R★ from it): Rp/R★ 0.01504 +0.00104 −0.00104, i 88.46 +0.12 −0.14°, b 0.775 +0.040 −0.044, a/R★ 28.73 +1.08 −1.32.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 22710 m/s, mass < 294.5 M Jup (95%), e held.

![Kepler-310 b folded, Kepler](figures/Kepler-310_b_kepler_fold.svg)

## Kepler-310 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 21 | 6.33 | 0.03015 +0.00053 −0.00059 | 89.65 +0.09 −0.08 | 0.439 +0.073 −0.096 | 71.55 +3.19 −2.78 | 5.609 +0.070 −0.059 | 909 +32 −35 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 3.9 yr; T0 2455823.948719 ± 0.001110, P 56.47596113 ± 1.4e-4 d; χ²ᵣ 1.661, scatter 9.6 min (median error 6.33 min). No flag.

No period stands out in the O − C.

Period change (not significant): 46200 ± 24800 ms/yr (ΔBIC -2.731).

![O − C of Kepler-310 c](figures/Kepler-310_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.312 +0.270 −0.303 g/cm³, every a/R★ from it): Rp/R★ 0.03003 +0.00052 −0.00050, i 89.68 +0.08 −0.08°, b 0.402 +0.085 −0.090, a/R★ 73.05 +2.74 −3.35.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 19530 m/s, mass < 431.5 M Jup (95%), e held.

![Kepler-310 c folded, Kepler](figures/Kepler-310_c_kepler_fold.svg)

## Kepler-310 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.94) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | 15 | 12.8 | 0.02267 +0.00054 −0.00055 | 89.78 +0.09 −0.06 | 0.386 +0.088 −0.142 | 100.11 +4.27 −4.17 | 6.714 +0.116 −0.106 | 514 +25 −25 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.94; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 3.8 yr; T0 2455721.934264 ± 0.002470, P 92.87482373 ± 5.0e-4 d; χ²ᵣ 1.072, scatter 13.03 min (median error 12.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -129100 ± 82800 ms/yr (ΔBIC 0.1042).

![O − C of Kepler-310 d](figures/Kepler-310_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.312 +0.270 −0.303 g/cm³, every a/R★ from it): Rp/R★ 0.02251 +0.00050 −0.00057, i 89.81 +0.09 −0.08°, b 0.332 +0.116 −0.164, a/R★ 101.78 +3.81 −4.66.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 16410 m/s, mass < 422 M Jup (95%), e held.

![Kepler-310 d folded, Kepler](figures/Kepler-310_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-310 b, Kepler-310 c, Kepler-310 d subtracted; 78,391 points over 246.346 d, white noise 13430 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 8.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.65371 d | 67730 | 5.48 | 34.73 | 2 | unstable (single event: one transit carries 100% of the SNR²; odd/even depths differ by 13.4σ (68152 and 14412 ppm): an eclipsing binary at 119.3074 d?; odd/even transits offset by -66.5 min (3.3σ): an eccentric eclipsing binary at 119.3074 d?) |
| 64.25263 d | 37030 | 2 | 25.45 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 3, -14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.3σ; odd/even depths differ by 20.5σ (6879 and 66738 ppm): an eclipsing binary at 128.5053 d?) |
| 69.48475 d | 34560 | 2.18 | 25.03 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.3σ; odd/even depths differ by 21.6σ (5685 and 66187 ppm): an eclipsing binary at 138.9695 d?) |
| 57.85454 d | 30460 | 2.18 | 22.81 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 16.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ (6357 and 30461 ppm): an eclipsing binary at 115.7091 d?) |
| 41.69085 d | 24170 | 2.18 | 21.61 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 20.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.8σ; odd/even depths differ by 25.1σ (5005 and 66182 ppm): an eclipsing binary at 83.3817 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-310 b, Kepler-310 c, Kepler-310 d subtracted; 470,642 points over 1459.46 d, white noise 204.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.15708 d | 115.8 | 1.98 | 6.75 | 44 | candidate |
| 3.725861 d | 69.29 | 0.6 | 5.757 | 81 | candidate |
| 0.6970971 d | 61.31 | 0.144 | 5.716 | 423 | candidate |
| 3.011261 d | 50.89 | 0.86 | 5.57 | 97 | candidate |
| 22.03036 d | 72.74 | 2.77 | 5.541 | 53 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-310 b, Kepler-310 c, Kepler-310 d subtracted; 549,185 points over 5594.69 d, white noise 211.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.43624 d | 116.9 | 2.98 | 5.596 | 20 | residue |
| 54.80296 d | 92.71 | 2.97 | 4.713 | 24 | residue |
| 14.62683 d | 50.86 | 2.63 | 4.541 | 87 | alias |
| 33.42791 d | 77.61 | 2.52 | 4.355 | 37 | candidate |
| 29.06123 d | 93.76 | 1.52 | 4.247 | 35 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

