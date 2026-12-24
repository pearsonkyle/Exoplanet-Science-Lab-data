# Kepler-512

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28448711 | 10 | 30 min, 2 min, 3 min | 136,436 | 2458683 to 2460584 |
| Kepler | kplr011259686 | 18 | 29 min, 59 s | 263,145 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 4.809 ppt. ZTF g: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-512 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 28 | 8.07 | 0.01945 +0.00026 −0.00024 | 89.37 +0.13 −0.12 | 0.457 +0.063 −0.079 | 41.22 +1.65 −1.58 | 5.818 +0.043 −0.040 | 378 +10 −9 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 28 times over 4.0 yr; T0 2455611.443172 ± 0.001680, P 34.43580679 ± 1.6e-4 d; χ²ᵣ 3.92, scatter 12.24 min (median error 8.07 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 37060 ± 21900 ms/yr (ΔBIC -7.862).

![O − C of Kepler-512 b](figures/Kepler-512_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 12240 m/s, mass < 244.1 M Jup (95%), e held.

![Kepler-512 b folded, Kepler](figures/Kepler-512_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-512 b subtracted; 135,852 points over 1900.97 d, white noise 4101 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.79232 d | 4947 | 1.78 | 7.283 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 86.85549 d | 3909 | 2.11 | 6.986 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 76.16447 d | 2824 | 2.11 | 6.67 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 85.42301 d | 3264 | 2.3 | 6.5 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 94.14253 d | 2643 | 5.31 | 6.264 | 2 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-512 b subtracted; 262,556 points over 1470.42 d, white noise 101.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.13. Listed: 18.52377 d (105.1 ppm, SNR 9.058, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.52377 d | 105.1 | 1.04 | 9.058 | 14 | candidate |
| 9.261813 d | 59.51 | 0.984 | 7.112 | 16 | alias (odd/even depths differ by 3.3σ; odd/even depths differ by 5.3σ (16 and 103 ppm): an eclipsing binary at 18.5236 d?) |
| 70.67793 d | 44.53 | 8.54 | 6.173 | 16 | candidate |
| 24.80599 d | 32.23 | 5.46 | 5.473 | 41 | alias |
| 12.94886 d | 27.74 | 3.11 | 4.795 | 76 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-512 b subtracted; 398,431 points over 5630.8 d, white noise 106.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.52375 d | 108 | 0.987 | 9.301 | 21 | candidate |
| 32.9033 d | 76.25 | 1.65 | 6.616 | 36 | alias |
| 75.74117 d | 41.94 | 10.3 | 5.853 | 16 | alias |
| 56.66367 d | 45.34 | 4.87 | 5.113 | 24 | alias |
| 39.93344 d | 32.28 | 7.06 | 4.758 | 27 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

