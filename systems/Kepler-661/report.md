# Kepler-661

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164557360 | 3 | 2 min | 47,006 | 2460480 to 2460559 |
| Kepler | kplr010583066 | 20 | 29 min, 59 s | 274,620 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 30.18 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.41 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-661 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.49) | — | — | — | — | — | — | — | not run |
| Kepler | 202 | folded (SNR 58.9) | — | 0.04426 +0.00080 −0.00091 | 87.51 +0.17 −0.18 | 0.803 +0.021 −0.026 | 18.47 +0.87 −0.80 | 1.669 +0.039 −0.035 | 1959 +71 −79 | ok, 200 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 228 transits folded at one period: T0 2455691.94348 ± 0.0013, P 6.0293127 ± 0.0000186 d, 1610 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-661 b folded, Kepler](figures/Kepler-661_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-661 b subtracted; 46,723 points over 79.3177 d, white noise 34110 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.15395 d | 33770 | 2.94 | 7.199 | 1 |  (1 transit with data) |
| 37.11605 d | 20710 | 2.59 | 6.464 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (11068 and 35093 ppm): an eclipsing binary at 74.2321 d?) |
| 25.02303 d | 15110 | 2.91 | 6.141 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?)) |
| 19.24968 d | 16150 | 2.45 | 6.127 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |
| 30.68721 d | 14270 | 3 | 5.893 | 3 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-661 b subtracted; 273,842 points over 1459.45 d, white noise 612.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.697223 d | 228.1 | 0.218 | 6.056 | 90 | alias |
| 4.287976 d | 187.5 | 0.777 | 6.053 | 36 | alias |
| 4.432944 d | 200.3 | 0.666 | 5.89 | 35 | candidate |
| 0.5972588 d | 105.2 | 0.291 | 5.52 | 253 | alias |
| 3.535328 d | 174.4 | 0.582 | 5.231 | 43 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-661 b subtracted; 320,680 points over 5594.69 d, white noise 616.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.41758 d | 322.9 | 2.39 | 5.394 | 28 | alias |
| 17.41605 d | 284.2 | 1.05 | 5.173 | 27 | candidate |
| 30.66129 d | 313.5 | 1.27 | 4.862 | 28 | alias |
| 21.06888 d | 247.6 | 1.37 | 4.732 | 49 | alias |
| 59.6478 d | 253 | 3.57 | 4.575 | 22 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

