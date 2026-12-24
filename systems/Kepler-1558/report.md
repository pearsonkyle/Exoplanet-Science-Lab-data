# Kepler-1558

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158322085 | 11 | 30 min, 10 min, 2 min | 84,710 | 2458683 to 2460559 |
| Kepler | kplr010000941 | 18 | 29 min, 59 s | 163,735 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 10.62 d in 1 of 4 sectors (not reliable); over 10 d on a star of V 13.8: PDC may have taken part of it out; 5-95 % range 8.906 ppt. ZTF g: 13.13 d in 8 of 8 seasons, rms beyond its errors 24.21 mmag (an upper bound). ZTF r: 13.08 d in 7 of 9 seasons, rms beyond its errors 21.81 mmag (an upper bound). Rotation period: **13.13 d** (ZTF g).

## Kepler-1558 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 77 | not recovered (fold SNR 3.69) | — | — | — | — | — | — | — | not run |
| Kepler | 358 | folded (SNR 11.7) | — | 0.00833 +0.00044 −0.00045 | 88.00 +0.91 −0.62 | 0.426 +0.119 −0.193 | 12.14 +0.42 −0.43 | 2.016 +0.123 −0.119 | 69 +8 −7 | ok, 353 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 383 transits folded at one period: T0 2455695.70865 ± 0.00132, P 3.5047077 ± 0.0000109 d, 70.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 10900 m/s, mass < 77.18 M Jup (95%), e held.

![Kepler-1558 b folded, Kepler](figures/Kepler-1558_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1558 b subtracted; 84,225 points over 1875.84 d, white noise 4388 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.82287 d | 81680 | 0.64 | 20.23 | 0 | threshold (0 transits with data) |
| 99.48924 d | 79120 | 0.448 | 20.12 | 0 |  (0 transits with data) |
| 69.17894 d | 35030 | 0.262 | 13.46 | 0 |  (0 transits with data) |
| 82.56061 d | 30260 | 0.262 | 13.13 | 1 |  (1 transit with data) |
| 58.41551 d | 20860 | 0.262 | 11.62 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1558 b subtracted; 162,997 points over 1459.45 d, white noise 146.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.60554 d | 523.7 | 5.02 | 24.83 | 16 | threshold (inconsistent depths: χ²/dof 25.1; odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (646 and 427 ppm): an eclipsing binary at 161.2111 d?; secondary eclipse at phase 0.744, 90% of the transit's depth (SNR 21.3): a companion that bright is a star (eclipsing binary)) |
| 0.9375825 d | 45.02 | 8.82 | 23.8 | 1343 | threshold (inconsistent depths: χ²/dof 5.9; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (40 and 53 ppm): an eclipsing binary at 1.8752 d?; odd/even transits offset by -86.0 min (7.0σ): an eccentric eclipsing binary at 1.8752 d?) |
| 0.7397089 d | 43.4 | 6.92 | 23.4 | 1699 | threshold (inconsistent depths: χ²/dof 6.0) |
| 0.8222979 d | 41.44 | 8.16 | 22.5 | 1525 | threshold (inconsistent depths: χ²/dof 5.7) |
| 0.666037 d | 40.06 | 6.44 | 22.23 | 1879 | threshold (inconsistent depths: χ²/dof 6.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1558 b subtracted; 247,250 points over 5594.69 d, white noise 151.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.63069 d | 419.1 | 8.47 | 26.08 | 19 | threshold (inconsistent depths: χ²/dof 17.6; odd/even depths differ by 4.5σ; odd/even depths differ by 4.3σ (352 and 491 ppm): an eclipsing binary at 161.2614 d?; odd/even transits offset by 47.1 min (3.8σ): an eccentric eclipsing binary at 161.2614 d?; secondary eclipse at phase 0.129, 76% of the transit's depth (SNR 19.2): a companion that bright is a star (eclipsing binary)) |
| 0.6660576 d | 52.68 | 2.29 | 21.23 | 2266 | variability (inconsistent depths: χ²/dof 4.0) |
| 0.8222926 d | 55.86 | 2.45 | 20.79 | 1832 | variability (inconsistent depths: χ²/dof 4.0; secondary eclipse at phase 0.808, 40% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 0.9376305 d | 58.24 | 2.56 | 20.66 | 1611 | variability (inconsistent depths: χ²/dof 4.1; secondary eclipse at phase 0.171, 36% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 0.7396957 d | 53.09 | 2.37 | 20.57 | 2041 | variability (inconsistent depths: χ²/dof 4.0) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

