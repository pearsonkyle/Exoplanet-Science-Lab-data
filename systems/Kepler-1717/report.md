# Kepler-1717

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27396246 | 13 | 30 min, 2 min, 3 min | 189,925 | 2458683 to 2460584 |
| Kepler | kplr011566064 | 17 | 29 min, 59 s | 91,077 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 8.531 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1717 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 8.92) | — | 0.01663 +0.00149 −0.00128 | 88.34 +0.56 −0.56 | 0.812 +0.075 −0.137 | 28.09 +7.10 −5.20 | 5.096 +0.327 −0.330 | 277 +52 −41 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455703.71280 ± 0.00638, P 30.6529242 ± 0.000464 d, 237 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 41020 m/s, mass < 1066 M Jup (95%), e held.

![Kepler-1717 b folded, Kepler](figures/Kepler-1717_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1717 b subtracted; 189,096 points over 1900.97 d, white noise 7936 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.73. Listed: 66.67214 d (14890 ppm, SNR 10.97, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.67214 d | 14890 | 0.944 | 10.97 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 10, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (21356 and 8312 ppm): an eclipsing binary at 133.3443 d?) |
| 29.33401 d | 3620 | 2.19 | 8.603 | 11 | unstable (inconsistent depths: χ²/dof 6.4; odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (5106 and 2409 ppm): an eclipsing binary at 58.6680 d?) |
| 81.5458 d | 5450 | 5.68 | 8.6 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 57.1413 d | 4320 | 4.82 | 8.149 | 3 | candidate (single event: one transit carries 75% of the SNR²; odd/even transits offset by -100.0 min (4.2σ): an eccentric eclipsing binary at 114.2826 d?) |
| 14.66736 d | 2619 | 1.89 | 8.068 | 19 | candidate (one transit deviates (epoch 126, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (1465 and 3767 ppm): an eclipsing binary at 29.3347 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1717 b subtracted; 90,749 points over 1459.45 d, white noise 132.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.79. Listed: 76.05319 d (1236 ppm, SNR 31.21, 18 transits); 50.70081 d (900.3 ppm, SNR 26.83, 25 transits); 21.72874 d (379.5 ppm, SNR 17.45, 58 transits); 16.90085 d (316.7 ppm, SNR 16.48, 78 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.05319 d | 1236 | 5.83 | 31.21 | 18 | threshold (inconsistent depths: χ²/dof 101.8; odd/even depths differ by 32.8σ; odd/even depths differ by 32.9σ (31 and 2640 ppm): an eclipsing binary at 152.1064 d?) |
| 50.70081 d | 900.3 | 5.59 | 26.83 | 25 | threshold (inconsistent depths: χ²/dof 81.0) |
| 38.0257 d | 659.8 | 5.7 | 23.22 | 35 | alias (inconsistent depths: χ²/dof 62.8; odd/even depths differ by 21.1σ; odd/even depths differ by 21.0σ (1244 and 52 ppm): an eclipsing binary at 76.0514 d?) |
| 30.42152 d | 523.4 | 5.08 | 20.12 | 43 | residue (inconsistent depths: χ²/dof 55.5) |
| 25.35016 d | 412.8 | 6.21 | 18.65 | 52 | alias (inconsistent depths: χ²/dof 44.6; odd/even depths differ by 18.4σ; odd/even depths differ by 18.2σ (848 and 39 ppm): an eclipsing binary at 50.7003 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1717 b subtracted; 279,845 points over 5619.82 d, white noise 136.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.25. Listed: 76.05203 d (1226 ppm, SNR 33.7, 23 transits); 50.7009 d (898.6 ppm, SNR 28.94, 31 transits); 21.72909 d (379.3 ppm, SNR 18.86, 73 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.05203 d | 1226 | 5.89 | 33.7 | 23 | threshold (inconsistent depths: χ²/dof 89.0; odd/even depths differ by 35.4σ; odd/even depths differ by 35.2σ (27 and 2612 ppm): an eclipsing binary at 152.1041 d?) |
| 50.7009 d | 898.6 | 5.6 | 28.94 | 31 | threshold (inconsistent depths: χ²/dof 76.1) |
| 38.0267 d | 685.2 | 5.25 | 25.46 | 44 | alias (inconsistent depths: χ²/dof 57.9; odd/even depths differ by 23.1σ; odd/even depths differ by 23.1σ (1296 and 54 ppm): an eclipsing binary at 76.0534 d?) |
| 30.42133 d | 523.6 | 5.12 | 21.73 | 54 | residue (inconsistent depths: χ²/dof 50.6) |
| 25.35046 d | 431 | 5.72 | 20.47 | 67 | alias (inconsistent depths: χ²/dof 41.2; odd/even depths differ by 20.3σ; odd/even depths differ by 20.1σ (888 and 36 ppm): an eclipsing binary at 50.7009 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

