# Kepler-527

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159642269 | 11 | 30 min, 10 min, 2 min | 97,017 | 2458683 to 2460559 |
| Kepler | kplr010337258 | 19 | 29 min, 59 s | 221,951 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 6.255 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-527 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | 75 | 15.8 | 0.01826 +0.00024 −0.00024 | 89.66 +0.23 −0.28 | 0.098 +0.077 −0.065 | 16.31 +0.28 −0.32 | 6.294 +0.099 −0.089 | 333 +9 −9 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 9 windows (the model integrates over the longer exposure).

**All missions on one line:** 75 times over 4.0 yr; T0 2455706.990037 ± 0.002910, P 13.28536531 ± 9.1e-5 d; χ²ᵣ 7.291, scatter 66.71 min (median error 15.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -526.5 ± 16000 ms/yr (ΔBIC 4.31).

![O − C of Kepler-527 b](figures/Kepler-527_b_oc.svg)

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 7247 m/s, mass < 75.2 M Jup (95%), e held.

![Kepler-527 b folded, Kepler](figures/Kepler-527_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-527 b subtracted; 96,454 points over 1875.84 d, white noise 4484 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.91443 d | 255900 | 0.415 | 86.24 | 0 | residue (0 transits with data) |
| 94.35004 d | 241000 | 0.415 | 83.53 | 0 | residue (0 transits with data) |
| 85.02856 d | 159800 | 0.415 | 69.36 | 1 | residue (1 transit with data) |
| 95.76083 d | 164300 | 0.415 | 68.73 | 0 | residue (0 transits with data) |
| 51.72219 d | 130600 | 0.415 | 62.99 | 0 | residue (0 transits with data; odd/even depths differ by 62.4σ (8240 and 268774 ppm): an eclipsing binary at 103.4444 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-527 b subtracted; 221,377 points over 1470.42 d, white noise 125.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.19. Listed: 64.01915 d (1308 ppm, SNR 36.68, 8 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.68327 d | 1643 | 1.28 | 41.37 | 7 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 95.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 74.4σ; odd/even depths differ by 52.1σ (107 and 4469 ppm): an eclipsing binary at 159.3665 d?) |
| 67.78695 d | 1441 | 1.25 | 39.16 | 7 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 1802.5) |
| 72.27762 d | 1376 | 1.24 | 36.9 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 92.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 42.1σ; odd/even depths differ by 33.1σ (38 and 2470 ppm): an eclipsing binary at 144.5552 d?) |
| 64.01915 d | 1308 | 1.23 | 36.68 | 8 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 3, 97.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.0σ; odd/even depths differ by 29.4σ (2248 and 170 ppm): an eclipsing binary at 128.0383 d?) |
| 39.84192 d | 824.1 | 1.23 | 29.59 | 14 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 5, 106.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.9σ; odd/even depths differ by 29.0σ (1662 and 45 ppm): an eclipsing binary at 79.6838 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-527 b subtracted; 317,810 points over 5605.67 d, white noise 130 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.22424 d | 1871 | 1.26 | 45.59 | 12 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 108.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 80.6σ; odd/even depths differ by 84.0σ (81 and 8295 ppm): an eclipsing binary at 192.4485 d?) |
| 79.68243 d | 1669 | 1.28 | 44.11 | 10 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 108.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.6σ; odd/even depths differ by 54.6σ (79 and 4324 ppm): an eclipsing binary at 159.3649 d?) |
| 80.58012 d | 1581 | 1.28 | 42.63 | 7 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 102.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 78.3σ; odd/even depths differ by 47.4σ (163 and 3670 ppm): an eclipsing binary at 161.1602 d?) |
| 86.86388 d | 1587 | 1.32 | 42.06 | 7 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 98.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 80.6σ; odd/even depths differ by 44.6σ (46 and 3368 ppm): an eclipsing binary at 173.7278 d?) |
| 88.63977 d | 1496 | 1.22 | 41.53 | 9 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 105.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 73.0σ; odd/even depths differ by 45.8σ (122 and 3481 ppm): an eclipsing binary at 177.2795 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

