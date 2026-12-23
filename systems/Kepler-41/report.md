# Kepler-41

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271042217 | 6 | 2 min | 109,389 | 2459391 to 2460559 |
| Kepler | kplr009410930 | 22 | 29 min, 59 s | 479,399 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 14.6 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.554 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-41 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | folded (SNR 37) | — | 0.10249 +0.00171 −0.00174 | 82.77 +0.79 −0.67 | 0.651 +0.036 −0.046 | 5.17 +0.22 −0.19 | 2.470 +0.052 −0.051 | 10504 +353 −354 | ok, 81 windows |
| Kepler | 650 | 648 | 0.61 | — | — | — | — | — | — | no posterior, 648 windows |

TESS: too shallow to time transit by transit; all 90 transits folded at one period: T0 2459974.61994 ± 0.00183, P 1.8555601 ± 0.00001 d, 10300 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 160 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 2.1 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 648 times over 4.0 yr; T0 2455675.292904 ± 0.000018, P 1.85555750 ± 8.3e-8 d; χ²ᵣ 1.198, scatter 0.7394 min (median error 0.61 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 11.71 ± 13.9 ms/yr (ΔBIC 5.621).

![O − C of Kepler-41 b](figures/Kepler-41_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 664 times over 15.3 yr (Kepler 648, TESS 16): dP/dt -0.1006 ± 7.69 ms/yr (ΔBIC 6.498). No flag; Q′★ above 1.3e+4 (95%) if the planet raises the tide.

![All published times of Kepler-41 b](figures/Kepler-41_b_baseline.svg)

![Kepler-41 b folded, TESS](figures/Kepler-41_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-41 b subtracted; 108,926 points over 1168.55 d, white noise 15700 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.17755 d | 6017 | 2.36 | 5.9 | 4 | candidate |
| 52.70905 d | 4695 | 5.5 | 5.831 | 3 | candidate |
| 11.22321 d | 3430 | 1.75 | 5.088 | 13 | candidate |
| 10.99167 d | 4924 | 0.802 | 4.99 | 14 | candidate |
| 5.20433 d | 2203 | 1.79 | 4.893 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-41 b subtracted; 478,382 points over 1459.45 d, white noise 252 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.855559 d | 625.4 | 0.257 | 42.86 | 158 | residue |
| 0.9277781 d | 328 | 0.271 | 32.54 | 317 | residue (odd/even depths differ by 28.0σ (47 and 610 ppm): an eclipsing binary at 1.8556 d?) |
| 3.711112 d | 639.5 | 0.274 | 32.16 | 79 | residue |
| 5.566674 d | 577.4 | 0.314 | 25.24 | 54 | residue |
| 0.6185186 d | 192.1 | 0.316 | 25.22 | 478 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-41 b subtracted; 587,499 points over 5594.69 d, white noise 258.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.855571 d | 568.3 | 0.378 | 47.69 | 241 | residue (odd/even transits offset by -1.2 min (5.1σ): an eccentric eclipsing binary at 3.7111 d?) |
| 0.9277825 d | 308.9 | 0.363 | 35.82 | 483 | residue (odd/even depths differ by 33.1σ (31 and 602 ppm): an eclipsing binary at 1.8556 d?) |
| 3.71114 d | 580.4 | 0.356 | 33.48 | 120 | residue |
| 5.566682 d | 715.9 | 0.319 | 32.07 | 80 | residue |
| 0.6185198 d | 214.7 | 0.326 | 28.94 | 725 | residue (odd/even transits offset by -1.2 min (3.5σ): an eccentric eclipsing binary at 1.2370 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

