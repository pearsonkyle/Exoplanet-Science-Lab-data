# Kepler-489

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122607554 | 7 | 30 min, 10 min, 2 min, 3 min | 44,733 | 2458683 to 2460367 |
| Kepler | kplr002987027 | 22 | 29 min, 59 s | 480,736 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 10.48 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 7.094 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 1.79 mmag (an upper bound).

## Kepler-489 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 12.1) | — | 0.08672 +0.00430 −0.00408 | 89.43 +0.31 −0.22 | 0.352 +0.123 −0.193 | 35.28 +1.20 −1.21 | 3.839 +0.131 −0.140 | 7520 +764 −692 | ok, 10 windows |
| Kepler | 69 | 69 | 0.666 | 0.09140 +0.00069 −0.00056 | 89.66 +0.15 −0.11 | 0.213 +0.067 −0.089 | 35.79 +0.49 −0.56 | 3.947 +0.009 −0.010 | 8354 +126 −102 | ok, 69 windows |

TESS: too shallow to time transit by transit; all 14 transits folded at one period: T0 2459527.78483 ± 0.00311, P 17.2761922 ± 0.00011 d, 7680 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 18 windows (the model integrates over the longer exposure).

**All missions on one line:** 69 times over 3.9 yr; T0 2455640.614890 ± 0.000057, P 17.27629408 ± 2.4e-6 d; χ²ᵣ 1.163, scatter 0.7113 min (median error 0.666 min). No flag.

No period stands out in the O − C.

Period change (not significant): 449.5 ± 411 ms/yr (ΔBIC 2.844).

![O − C of Kepler-489 b](figures/Kepler-489_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 4892 m/s, mass < 55.72 M Jup (95%), e held.

**Long baseline:** 70 times over 14.66 yr (Kepler 69, TESS 1): dP/dt 97.51 ± 198 ms/yr (ΔBIC 4.007). No flag.

![All published times of Kepler-489 b](figures/Kepler-489_b_baseline.svg)

![Kepler-489 b folded, TESS](figures/Kepler-489_b_tess_fold.svg)

![Kepler-489 b folded, Kepler](figures/Kepler-489_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-489 b subtracted; 44,520 points over 1684.07 d, white noise 8798 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.12433 d | 97980 | 1.32 | 31.01 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.4σ; another planet's transit or a gap's edge?)) |
| 64.09042 d | 97850 | 1.32 | 31 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.3σ; odd/even depths differ by 31.9σ (18210 and 223031 ppm): an eclipsing binary at 128.1808 d?) |
| 70.49947 d | 97810 | 1.32 | 31 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.4σ; another planet's transit or a gap's edge?)) |
| 74.7834 d | 68580 | 1.43 | 26.49 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.7σ; another planet's transit or a gap's edge?)) |
| 98.63679 d | 66290 | 1.23 | 24.48 | 3 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 663.1; odd/even depths differ by 36.3σ; odd/even depths differ by 36.6σ (7922 and 227522 ppm): an eclipsing binary at 197.2736 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-489 b subtracted; 479,678 points over 1459.45 d, white noise 214.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.27643 d | 464.8 | 0.327 | 12.94 | 18 | residue |
| 34.55339 d | 433.1 | 0.412 | 10.65 | 9 | residue |
| 8.638141 d | 234.2 | 0.342 | 9.408 | 35 | residue (odd/even depths differ by 7.2σ (93 and 446 ppm): an eclipsing binary at 17.2763 d?) |
| 51.83102 d | 143.6 | 4.33 | 8.432 | 22 | residue (inconsistent depths: χ²/dof 4.7) |
| 25.9155 d | 87.56 | 4.07 | 7.137 | 45 | residue (inconsistent depths: χ²/dof 3.7; odd/even depths differ by 5.0σ; odd/even depths differ by 4.8σ (34 and 151 ppm): an eclipsing binary at 51.8310 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-489 b subtracted; 524,366 points over 5402.92 d, white noise 223.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.83498 d | 189.7 | 1.77 | 7.021 | 26 | residue (inconsistent depths: χ²/dof 3.3) |
| 28.88152 d | 113.4 | 2.46 | 6.683 | 46 | candidate |
| 56.155 d | 132.1 | 2.43 | 6.006 | 26 | alias (one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 53.99827 d | 153.7 | 1.71 | 5.579 | 24 | candidate |
| 14.40453 d | 62.11 | 2.39 | 5.298 | 98 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

