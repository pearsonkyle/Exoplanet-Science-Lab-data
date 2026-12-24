# PH1

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170348142 | 8 | 2 min, 10 min | 91,807 | 2458683 to 2460559 |
| Kepler | kplr004862625 | 19 | 29 min, 59 s | 201,201 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 13.18 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 7.06 mmag (an upper bound).

## PH1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 0.92) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | not recovered (fold SNR 4.41) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.41; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** PH1 b subtracted; 91,380 points over 1875.85 d, white noise 12810 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.37. Listed: 20.0002 d (11430 ppm, SNR 17.86, 9 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.0002 d | 11430 | 3.17 | 17.86 | 9 | threshold |
| 90.00106 d | 12450 | 3.13 | 13.69 | 4 | alias (one transit deviates (epoch 12, -3.4σ; another planet's transit or a gap's edge?)) |
| 60.00071 d | 12450 | 3.13 | 13.69 | 4 | alias (one transit deviates (epoch 18, -3.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.334, 95% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 45.00053 d | 12450 | 3.13 | 13.69 | 4 | alias (one transit deviates (epoch 24, -3.4σ; another planet's transit or a gap's edge?)) |
| 10.00016 d | 6384 | 2.72 | 13.21 | 19 | alias (inconsistent depths: χ²/dof 9.0; odd/even depths differ by 11.5σ; odd/even depths differ by 11.6σ (1079 and 12232 ppm): an eclipsing binary at 20.0003 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** PH1 b subtracted; 196,456 points over 1459.46 d, white noise 189.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.21. Listed: 20.00023 d (12890 ppm, SNR 230.6, 7 transits); 4.000515 d (448.2 ppm, SNR 54.99, 288 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.00023 d | 12890 | 2.02 | 230.6 | 7 | threshold (odd/even depths differ by 3.1σ (12951 and 13302 ppm): an eclipsing binary at 40.0005 d?; secondary eclipse at phase 0.393, 1297 ppm (SNR 59.0): the planet's dayside, or an eclipsing binary) |
| 40.0004 d | 13050 | 1.99 | 171.3 | 4 | alias (odd/even transits offset by 2.6 min (13.2σ): an eccentric eclipsing binary at 80.0008 d?; secondary eclipse at phase 0.500, 89% of the transit's depth (SNR 145.6): a companion that bright is a star (eclipsing binary)) |
| 60.00115 d | 12630 | 2.04 | 144.7 | 3 | alias (odd/even depths differ by 3.2σ (13209 and 12622 ppm): an eclipsing binary at 120.0023 d?; odd/even transits offset by -5.5 min (27.4σ): an eccentric eclipsing binary at 120.0023 d?; secondary eclipse at phase 0.667, 104% of the transit's depth (SNR 127.3): a companion that bright is a star (eclipsing binary)) |
| 100.0015 d | 12190 | 2.41 | 128.1 | 2 | alias (single event: one transit carries 50% of the SNR²; odd/even depths differ by 4.1σ (12741 and 11957 ppm): an eclipsing binary at 200.0029 d?; odd/even transits offset by -2.5 min (8.6σ): an eccentric eclipsing binary at 200.0029 d?; secondary eclipse at phase 0.200, 60% of the transit's depth (SNR 89.0): a companion that bright is a star (eclipsing binary)) |
| 80.0013 d | 12860 | 2.06 | 126 | 2 | alias (single event: one transit carries 51% of the SNR²; secondary eclipse at phase 0.250, 88% of the transit's depth (SNR 118.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** PH1 b subtracted; 286,897 points over 5594.7 d, white noise 196 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 21. Listed: 20.00021 d (13000 ppm, SNR 241.3, 16 transits); 4.000518 d (455.3 ppm, SNR 57.24, 335 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.00021 d | 13000 | 2.02 | 241.3 | 16 | threshold (odd/even depths differ by 4.0σ (12883 and 13318 ppm): an eclipsing binary at 40.0004 d?; secondary eclipse at phase 0.393, 1300 ppm (SNR 61.8): the planet's dayside, or an eclipsing binary) |
| 40.00048 d | 13030 | 1.99 | 179 | 9 | alias (odd/even transits offset by 2.7 min (14.6σ): an eccentric eclipsing binary at 80.0010 d?; secondary eclipse at phase 0.500, 90% of the transit's depth (SNR 153.6): a companion that bright is a star (eclipsing binary)) |
| 60.0009 d | 12590 | 2.04 | 151.1 | 5 | alias (odd/even transits offset by -6.1 min (21.8σ): an eccentric eclipsing binary at 120.0018 d?; secondary eclipse at phase 0.667, 97% of the transit's depth (SNR 129.9): a companion that bright is a star (eclipsing binary)) |
| 80.00129 d | 12960 | 2.06 | 132.4 | 4 | alias (single event: one transit carries 51% of the SNR²; secondary eclipse at phase 0.250, 91% of the transit's depth (SNR 125.5): a companion that bright is a star (eclipsing binary)) |
| 99.99853 d | 6433 | 3.74 | 107.1 | 5 | alias (inconsistent depths: χ²/dof 146.6; odd/even depths differ by 9.5σ; odd/even depths differ by 5.4σ (6780 and 6128 ppm): an eclipsing binary at 199.9971 d?; secondary eclipse at phase 0.200, 79% of the transit's depth (SNR 82.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

