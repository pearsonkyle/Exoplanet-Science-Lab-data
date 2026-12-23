# Kepler-490

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271424111 | 8 | 2 min | 144,037 | 2459391 to 2460559 |
| Kepler | kplr010019708 | 22 | 29 min, 59 s | 479,399 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 39.63 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 57.6 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-490 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | folded (SNR 13.2) | — | 0.09031 +0.00442 −0.00407 | 85.59 +1.32 −1.04 | 0.528 +0.092 −0.141 | 6.89 +0.43 −0.40 | 3.486 +0.122 −0.126 | 8155 +818 −719 | ok, 63 windows |
| Kepler | 370 | 370 | 0.799 | 0.09298 +0.00023 −0.00016 | 87.52 +0.11 −0.23 | 0.325 +0.027 −0.014 | 7.51 +0.04 −0.06 | 3.485 +0.006 −0.003 | 8645 +42 −31 | ok, not converged, 370 windows |

TESS: too shallow to time transit by transit; all 69 transits folded at one period: T0 2459974.85236 ± 0.0027, P 3.2686952 ± 0.0000261 d, 7990 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 92 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 370 times over 4.0 yr; T0 2455656.907713 ± 0.000028, P 3.26869491 ± 2.3e-7 d; χ²ᵣ 1.019, scatter 1.091 min (median error 0.799 min). No flag.

No period stands out in the O − C.

Period change (not significant): -60.83 ± 39.1 ms/yr (ΔBIC 3.443).

![O − C of Kepler-490 b](figures/Kepler-490_b_oc.svg)

**Velocities:** no velocities.

![Kepler-490 b folded, TESS](figures/Kepler-490_b_tess_fold.svg)

![Kepler-490 b folded, Kepler](figures/Kepler-490_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-490 b subtracted; 143,473 points over 1168.55 d, white noise 28280 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.392301 d | 31180 | 5.88 | 65.45 | 49 | threshold (inconsistent depths: χ²/dof 22.1; odd/even depths differ by 26.9σ; odd/even depths differ by 26.9σ (44584 and 18948 ppm): an eclipsing binary at 8.7846 d?) |
| 8.784614 d | 44440 | 5.92 | 64.73 | 23 | alias (inconsistent depths: χ²/dof 11.5; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (41762 and 46727 ppm): an eclipsing binary at 17.5692 d?; secondary eclipse at phase 0.501, 42% of the transit's depth (SNR 28.6): a companion that bright is a star (eclipsing binary)) |
| 17.56939 d | 46000 | 6.08 | 50.25 | 12 | alias (inconsistent depths: χ²/dof 13.3; secondary eclipse at phase 0.502, 78% of the transit's depth (SNR 36.0): a companion that bright is a star (eclipsing binary)) |
| 2.196168 d | 15920 | 6.02 | 46.94 | 95 | alias (inconsistent depths: χ²/dof 33.8; odd/even depths differ by 45.7σ; odd/even depths differ by 44.6σ (214 and 30781 ppm): an eclipsing binary at 4.3923 d?) |
| 1.464095 d | 10890 | 6 | 38.8 | 140 | alias (inconsistent depths: χ²/dof 28.2; odd/even depths differ by 14.2σ; odd/even depths differ by 14.1σ (14974 and 7051 ppm): an eclipsing binary at 2.9282 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-490 b subtracted; 478,355 points over 1459.45 d, white noise 295.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.268693 d | 635.6 | 0.252 | 26.89 | 92 | residue |
| 4.392197 d | 116.8 | 5.9 | 21.11 | 285 | unstable (inconsistent depths: χ²/dof 2.4; odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (74 and 161 ppm): an eclipsing binary at 8.7844 d?) |
| 8.784504 d | 161.8 | 5.92 | 20.58 | 140 | alias (inconsistent depths: χ²/dof 2.9; secondary eclipse at phase 0.501, 44% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 1.634347 d | 325.4 | 0.265 | 19.81 | 179 | residue (odd/even depths differ by 18.3σ (624 and 36 ppm): an eclipsing binary at 3.2687 d?) |
| 6.537403 d | 657.3 | 0.245 | 19.11 | 45 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-490 b subtracted; 622,037 points over 5594.69 d, white noise 302.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.392297 d | 128.6 | 5.53 | 21.96 | 334 | unstable (inconsistent depths: χ²/dof 24.9; odd/even depths differ by 8.1σ; odd/even depths differ by 8.3σ (82 and 178 ppm): an eclipsing binary at 8.7846 d?) |
| 8.784628 d | 173.2 | 5.93 | 21.66 | 163 | alias (inconsistent depths: χ²/dof 43.8; secondary eclipse at phase 0.501, 43% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 2.196162 d | 81.01 | 4.4 | 17.17 | 664 | alias (inconsistent depths: χ²/dof 11.6; odd/even depths differ by 11.2σ; odd/even depths differ by 10.9σ (134 and 32 ppm): an eclipsing binary at 4.3923 d?) |
| 17.56927 d | 189.6 | 5.15 | 15.7 | 83 | alias (inconsistent depths: χ²/dof 31.0; secondary eclipse at phase 0.499, 94% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |
| 2.928165 d | 75.49 | 4.83 | 14.76 | 500 | alias (inconsistent depths: χ²/dof 12.3; odd/even transits offset by 67.0 min (3.6σ): an eccentric eclipsing binary at 5.8563 d?; secondary eclipse at phase 0.493, 51% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

