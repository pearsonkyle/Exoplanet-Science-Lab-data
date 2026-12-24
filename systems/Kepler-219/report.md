# Kepler-219

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158838045 | 12 | 30 min, 10 min, 2 min, 3 min | 95,200 | 2458683 to 2460559 |
| Kepler | kplr009884104 | 22 | 29 min, 59 s | 488,552 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.525 ppt. ZTF r: no period in 3 seasons, rms beyond its errors 5.261 mmag (an upper bound).

## Kepler-219 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 251 | folded (SNR 68.4) | — | 0.01751 +0.00032 −0.00030 | 88.58 +0.88 −0.72 | 0.256 +0.118 −0.156 | 10.36 +0.31 −0.40 | 3.328 +0.039 −0.042 | 307 +11 −10 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 266 transits folded at one period: T0 2455695.26700 ± 0.00284, P 4.5854720 ± 0.0000309 d, 334 ppm in the fold.

Kepler fit: 124 of 248 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.987 +0.050 −0.067 g/cm³, every a/R★ from it): Rp/R★ 0.01823 +0.00047 −0.00047, i 88.67 +0.75 −0.61°, b 0.239 +0.102 −0.133, a/R★ 10.31 +0.17 −0.24.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 13210 m/s, mass < 126.6 M Jup (95%), e held.

![Kepler-219 b folded, Kepler](figures/Kepler-219_b_kepler_fold.svg)

## Kepler-219 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | 46 | 9.93 | 0.02169 +0.00028 −0.00028 | 89.61 +0.26 −0.26 | 0.203 +0.126 −0.133 | 30.01 +0.58 −1.00 | 5.781 +0.052 −0.044 | 470 +12 −12 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 46 times over 3.9 yr; T0 2455707.157475 ± 0.001250, P 22.71448083 ± 6.9e-5 d; χ²ᵣ 1.767, scatter 15.96 min (median error 9.93 min). No flag.

No period stands out in the O − C.

Period change (not significant): -22330 ± 11500 ms/yr (ΔBIC -2.834).

![O − C of Kepler-219 c](figures/Kepler-219_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.987 +0.050 −0.067 g/cm³, every a/R★ from it): Rp/R★ 0.02165 +0.00035 −0.00040, i 89.70 +0.19 −0.23°, b 0.155 +0.113 −0.100, a/R★ 29.97 +0.50 −0.70.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 5388 m/s, mass < 85.13 M Jup (95%), e held.

![Kepler-219 c folded, Kepler](figures/Kepler-219_c_kepler_fold.svg)

## Kepler-219 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.34) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 26.3) | — | 0.01836 +0.00040 −0.00040 | 89.19 +0.08 −0.06 | 0.700 +0.029 −0.037 | 49.30 +2.12 −1.84 | 5.483 +0.100 −0.087 | 337 +15 −14 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455693.53170 ± 0.00483, P 47.9037152 ± 0.00055 d, 297 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.987 +0.050 −0.067 g/cm³, every a/R★ from it): Rp/R★ 0.01826 +0.00054 −0.00056, i 89.20 +0.05 −0.05°, b 0.689 +0.027 −0.039, a/R★ 49.29 +0.81 −1.15.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 11620 m/s, mass < 260.7 M Jup (95%), e held.

![Kepler-219 d folded, Kepler](figures/Kepler-219_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-219 b, Kepler-219 c, Kepler-219 d subtracted; 94,543 points over 1875.84 d, white noise 5954 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.85. Listed: 89.35867 d (71680 ppm, SNR 41.68, 2 transits); 70.97318 d (17560 ppm, SNR 28.02, 4 transits); 78.85692 d (15280 ppm, SNR 26.6, 4 transits); 99.496 d (19420 ppm, SNR 24.43, 2 transits); 75.75153 d (15560 ppm, SNR 22.19, 3 transits); 56.75072 d (14170 ppm, SNR 20.5, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.35867 d | 71680 | 0.998 | 41.68 | 2 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 12, 6.5σ; another planet's transit or a gap's edge?)) |
| 59.57241 d | 40710 | 0.906 | 31.26 | 4 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 223.8; odd/even depths differ by 25.2σ; odd/even depths differ by 28.9σ (76792 and 2610 ppm): an eclipsing binary at 119.1448 d?) |
| 44.67937 d | 35630 | 0.998 | 29.85 | 4 | residue (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 234.9; odd/even depths differ by 26.2σ; odd/even depths differ by 29.5σ (71575 and 1277 ppm): an eclipsing binary at 89.3587 d?) |
| 70.97318 d | 17560 | 4.32 | 28.02 | 4 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 127.7; odd/even depths differ by 13.5σ; odd/even depths differ by 12.2σ (21594 and 1950 ppm): an eclipsing binary at 141.9464 d?) |
| 54.98999 d | 28610 | 0.998 | 27.04 | 4 | residue (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 297.4; odd/even depths differ by 5.5σ; odd/even depths differ by 8.1σ (42214 and 24141 ppm): an eclipsing binary at 109.9800 d?; odd/even transits offset by 26.5 min (26.2σ): an eccentric eclipsing binary at 109.9800 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-219 b, Kepler-219 c, Kepler-219 d subtracted; 487,062 points over 1459.46 d, white noise 157.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.60087 d | 148 | 4.12 | 7.718 | 13 | alias (inconsistent depths: χ²/dof 9.4) |
| 84.84088 d | 100.4 | 6.95 | 7.487 | 14 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 15, 6.0σ; another planet's transit or a gap's edge?)) |
| 63.86881 d | 59 | 14.9 | 6.929 | 16 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 10.1; odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (32 and 111 ppm): an eclipsing binary at 127.7376 d?) |
| 8.572044 d | 23.41 | 9.54 | 6.434 | 135 | alias (one transit deviates (epoch 150, 8.0σ; another planet's transit or a gap's edge?)) |
| 3.191929 d | 14.05 | 9.63 | 6.353 | 363 | alias (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-219 b, Kepler-219 c, Kepler-219 d subtracted; 581,808 points over 5594.69 d, white noise 741.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.88187 d | 55.25 | 8.63 | 6.56 | 31 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 5.2; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (24 and 92 ppm): an eclipsing binary at 95.7637 d?) |
| 96.25637 d | 147.1 | 2.72 | 6.34 | 17 | alias (one transit deviates (epoch 0, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (38 and 252 ppm): an eclipsing binary at 192.5127 d?) |
| 85.87103 d | 101.4 | 4.85 | 5.923 | 15 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 8.5) |
| 95.13669 d | 112.3 | 3.92 | 5.579 | 16 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 13, 5.3σ; another planet's transit or a gap's edge?)) |
| 39.77845 d | 73.96 | 2.82 | 5.28 | 38 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 139, 17.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

