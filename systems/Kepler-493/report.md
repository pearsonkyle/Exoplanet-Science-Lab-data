# Kepler-493

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139104940 | 7 | 2 min | 128,259 | 2459420 to 2460559 |
| Kepler | kplr003762468 | 17 | 29 min, 59 s | 341,813 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 52 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-493 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | folded (SNR 11.5) | — | 0.09486 +0.00475 −0.00475 | 87.82 +1.40 −1.57 | 0.281 +0.173 −0.177 | 7.31 +0.38 −0.44 | 3.302 +0.132 −0.132 | 8999 +925 −879 | ok, 60 windows |
| Kepler | 307 | 307 | 2.01 | 0.08609 +0.00057 −0.00059 | 86.72 +0.60 −0.49 | 0.408 +0.050 −0.065 | 7.13 +0.19 −0.17 | 3.251 +0.016 −0.015 | 7412 +99 −102 | ok, 307 windows |

TESS: too shallow to time transit by transit; all 66 transits folded at one period: T0 2459990.18844 ± 0.00273, P 3.0039155 ± 0.000025 d, 9300 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 68 windows (the model integrates over the longer exposure).

**All missions on one line:** 307 times over 4.0 yr; T0 2455625.560718 ± 0.000133, P 3.00387645 ± 9.6e-7 d; χ²ᵣ 3.552, scatter 5.169 min (median error 2.01 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 359.97 d, half-amplitude 1.996 ± 0.149 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 9.45e-11.

![O − C of Kepler-493 b](figures/Kepler-493_b_oc.svg)

**Velocities:** no velocities.

![Kepler-493 b folded, TESS](figures/Kepler-493_b_tess_fold.svg)

![Kepler-493 b folded, Kepler](figures/Kepler-493_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-493 b subtracted; 127,771 points over 1139.21 d, white noise 45190 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.08285 d | 19270 | 2.89 | 6.039 | 4 | alias (single event: one transit carries 57% of the SNR²) |
| 24.73163 d | 19700 | 1.44 | 6.022 | 7 | candidate (single event: one transit carries 55% of the SNR²) |
| 12.37624 d | 11950 | 1.71 | 5.827 | 15 | candidate |
| 1.768338 d | 2604 | 5.11 | 5.774 | 105 | alias |
| 3.540321 d | 4010 | 3.85 | 5.324 | 51 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-493 b subtracted; 341,052 points over 1459.45 d, white noise 437.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.003843 d | 526.5 | 5.93 | 10.8 | 327 | residue (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.808, 87% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 1.546634 d | 242.8 | 16.7 | 10.69 | 659 | threshold (inconsistent depths: χ²/dof 1.8) |
| 1.504662 d | 279.1 | 10.8 | 10.02 | 664 | residue (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (367 and 190 ppm): an eclipsing binary at 3.0093 d?) |
| 1.006965 d | 211.9 | 10.7 | 9.258 | 990 | residue (inconsistent depths: χ²/dof 1.5) |
| 1.526003 d | 229.4 | 13.4 | 9.098 | 659 | threshold (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 3.8σ; odd/even depths differ by 4.1σ (145 and 352 ppm): an eclipsing binary at 3.0520 d?; odd/even transits offset by -292.3 min (3.1σ): an eccentric eclipsing binary at 3.0520 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-493 b subtracted; 468,936 points over 5594.7 d, white noise 456.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7525832 d | 257.7 | 4.02 | 11.43 | 1558 | variability (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (182 and 336 ppm): an eclipsing binary at 1.5052 d?) |
| 1.007065 d | 263.1 | 4.38 | 10.21 | 1161 | variability (inconsistent depths: χ²/dof 1.4) |
| 1.546634 d | 303 | 5.01 | 9.764 | 768 | variability (inconsistent depths: χ²/dof 1.6) |
| 3.00665 d | 481.1 | 2.59 | 9.671 | 386 | residue (inconsistent depths: χ²/dof 3.0) |
| 0.6008178 d | 179.3 | 3.77 | 8.779 | 1945 | variability (inconsistent depths: χ²/dof 1.6) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

