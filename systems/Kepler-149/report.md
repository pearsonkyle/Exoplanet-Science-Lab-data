# Kepler-149

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120638033 | 7 | 30 min, 10 min, 2 min | 50,329 | 2458683 to 2460533 |
| Kepler | kplr003217264 | 18 | 29 min, 59 s | 221,693 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 10.72 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 4.782 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 3.61 mmag (an upper bound).

## Kepler-149 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 43 | 3.22 | 0.04209 +0.00050 −0.00049 | 89.30 +0.12 −0.11 | 0.487 +0.058 −0.071 | 39.79 +1.56 −1.45 | 5.163 +0.032 −0.032 | 1772 +42 −41 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 43 times over 3.9 yr; T0 2455748.415418 ± 0.000343, P 29.19897713 ± 2.2e-5 d; χ²ᵣ 1.168, scatter 3.424 min (median error 3.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2718 ± 4160 ms/yr (ΔBIC 3.263).

![O − C of Kepler-149 b](figures/Kepler-149_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.427 +0.146 −0.134 g/cm³, every a/R★ from it): Rp/R★ 0.04197 +0.00045 −0.00044, i 89.33 +0.10 −0.10°, b 0.472 +0.052 −0.060, a/R★ 40.07 +1.32 −1.30.

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 27790 m/s, mass < 570.3 M Jup (95%), e held.

![Kepler-149 b folded, Kepler](figures/Kepler-149_b_kepler_fold.svg)

## Kepler-149 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 12.2) | — | 0.01389 +0.00063 −0.00059 | 89.71 +0.17 −0.13 | 0.308 +0.132 −0.181 | 61.00 +1.95 −2.12 | 6.682 +0.227 −0.305 | 193 +18 −16 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455683.26282 ± 0.00533, P 55.3286282 ± 0.000701 d, 186 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.427 +0.146 −0.134 g/cm³, every a/R★ from it): Rp/R★ 0.01403 +0.00058 −0.00061, i 89.70 +0.15 −0.13°, b 0.322 +0.127 −0.161, a/R★ 61.36 +2.02 −1.99.

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 19720 m/s, mass < 478.3 M Jup (95%), e held.

![Kepler-149 c folded, Kepler](figures/Kepler-149_c_kepler_fold.svg)

## Kepler-149 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | 6 | 5.23 | 0.04348 +0.00100 −0.00103 | 89.59 +0.02 −0.02 | 0.872 +0.012 −0.014 | 123.45 +4.52 −4.10 | 5.667 +0.128 −0.123 | 1891 +88 −89 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 2.6 yr; T0 2455564.340360 ± 0.001490, P 160.02010679 ± 7.1e-4 d; χ²ᵣ 1.032, scatter 4.613 min (median error 5.23 min). No flag.

![O − C of Kepler-149 d](figures/Kepler-149_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.427 +0.146 −0.134 g/cm³, every a/R★ from it): Rp/R★ 0.04288 +0.00066 −0.00076, i 89.60 +0.02 −0.02°, b 0.874 +0.010 −0.011, a/R★ 124.55 +4.11 −4.04.

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 51020 m/s, mass < 3767 M Jup (95%), e held.

![Kepler-149 d folded, Kepler](figures/Kepler-149_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-149 b, Kepler-149 c, Kepler-149 d subtracted; 50,056 points over 1849.77 d, white noise 9594 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.83335 d | 6167 | 3.28 | 7.617 | 4 | candidate |
| 23.68816 d | 6047 | 2.47 | 6.844 | 7 | alias (single event: one transit carries 54% of the SNR²) |
| 21.99583 d | 4507 | 2.23 | 6.311 | 9 | alias |
| 13.11831 d | 7006 | 0.656 | 6.147 | 11 | alias |
| 5.177954 d | 1817 | 3.25 | 6.076 | 36 | candidate (inconsistent depths: χ²/dof 2.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-149 b, Kepler-149 c, Kepler-149 d subtracted; 220,989 points over 1459.46 d, white noise 214.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.145488 d | 83.68 | 0.189 | 6.813 | 100 | candidate |
| 46.01224 d | 136.7 | 2.06 | 6.137 | 27 | alias |
| 55.26136 d | 124.3 | 3.28 | 6.135 | 22 | residue |
| 9.393204 d | 104.8 | 0.692 | 5.79 | 11 | candidate |
| 5.342213 d | 63.93 | 1 | 5.639 | 30 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-149 b, Kepler-149 c, Kepler-149 d subtracted; 271,107 points over 5568.63 d, white noise 219.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.00852 d | 648.3 | 4.38 | 30.56 | 16 | residue (inconsistent depths: χ²/dof 111.6; odd/even depths differ by 35.8σ; odd/even depths differ by 35.8σ (1558 and 15 ppm): an eclipsing binary at 160.0170 d?) |
| 53.33539 d | 494 | 3.03 | 23.79 | 25 | residue (inconsistent depths: χ²/dof 74.3; odd/even transits offset by -21.9 min (4.1σ): an eccentric eclipsing binary at 106.6708 d?) |
| 37.64399 d | 1232 | 0.29 | 21.22 | 5 | residue (odd/even depths differ by 5.2σ (1689 and 1085 ppm): an eclipsing binary at 75.2880 d?; odd/even transits offset by 10.4 min (39.4σ): an eccentric eclipsing binary at 75.2880 d?) |
| 40.00451 d | 314.9 | 4.27 | 20.95 | 34 | residue (inconsistent depths: χ²/dof 66.5; odd/even depths differ by 22.1σ; odd/even depths differ by 21.4σ (14 and 657 ppm): an eclipsing binary at 80.0090 d?) |
| 32.00348 d | 267.9 | 4.3 | 19.32 | 39 | residue (inconsistent depths: χ²/dof 59.4; odd/even transits offset by 13.6 min (3.1σ): an eccentric eclipsing binary at 64.0070 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

