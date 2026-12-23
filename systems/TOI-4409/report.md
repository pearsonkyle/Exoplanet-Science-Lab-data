# TOI-4409

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 382200986 | 38 | 30 min, 2 min | 466,224 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 38 sectors; 5-95 % range 2.493 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4409 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 2.13 | 0.09808 +0.00110 −0.00097 | 89.88 +0.07 −0.06 | 0.230 +0.106 −0.139 | 110.09 +2.40 −3.13 | 6.887 +0.049 −0.045 | 9619 +216 −189 | ok, 9 windows |

**All missions on one line:** 9 times over 7.1 yr; T0 2459446.317309 ± 0.001730, P 92.49185932 ± 1.7e-4 d; χ²ᵣ 11.78, scatter 6.933 min (median error 2.13 min). Flags: excess scatter.

Period change (not significant): 13780 ± 15600 ms/yr (ΔBIC -7.047).

![O − C of TOI-4409 b](figures/TOI-4409_b_oc.svg)

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 896.2 m/s, mass < 17.02 M Jup (95%), e held. The catalogue: K 2.53 m/s, 0.047 M Jup, e 0.036.

![TOI-4409 b folded, TESS](figures/TOI-4409_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4409 b subtracted; 464,042 points over 2720.49 d, white noise 2749 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.72159 d | 696.3 | 1.88 | 5.524 | 10 | unstable (single event: one transit carries 59% of the SNR²) |
| 61.5055 d | 589.4 | 1.82 | 5.444 | 15 | alias |
| 40.83169 d | 617.5 | 1.45 | 5.374 | 17 | candidate |
| 81.62348 d | 733.4 | 1.83 | 5.225 | 9 | unstable |
| 27.2508 d | 569.6 | 1.17 | 5.214 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

