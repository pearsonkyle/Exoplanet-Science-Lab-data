# Kepler-757

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360022783 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr006060203 | 22 | 29 min, 59 s | 456,854 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 19.48 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 4.189 d in 1 of 9 seasons (not reliable), rms beyond its errors 4.94 mmag (an upper bound).

## Kepler-757 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 1239 | folded (SNR 19) | — | 0.01125 +0.00064 −0.00070 | 77.20 +1.41 −1.48 | 0.789 +0.042 −0.055 | 3.54 +0.21 −0.21 | 1.433 +0.109 −0.077 | 126 +15 −15 | ok, 412 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1331 transits folded at one period: T0 2455694.60102 ± 0.00119, P 1.0226776 ± 0.00000289 d, 106 ppm in the fold.

Kepler fit: 412 of 1236 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-757 b folded, Kepler](figures/Kepler-757_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-757 b subtracted; 36,400 points over 52.6539 d, white noise 21310 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5071729 d | 3476 | 0.41 | 5.161 | 103 | alias |
| 0.5213619 d | 3105 | 0.508 | 4.993 | 98 | candidate |
| 2.551389 d | 4708 | 1.08 | 4.851 | 19 | candidate |
| 0.7968177 d | 2513 | 1.11 | 4.829 | 64 | candidate |
| 19.95705 d | 5160 | 5.43 | 4.805 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-757 b subtracted; 455,813 points over 1459.45 d, white noise 302.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.51063 d | 463.1 | 1.46 | 8.424 | 12 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 10, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.5σ (232 and 845 ppm): an eclipsing binary at 185.0213 d?) |
| 55.36738 d | 347.8 | 1.23 | 8.143 | 15 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 17, 12.4σ; another planet's transit or a gap's edge?); odd/even transits offset by -22.8 min (3.3σ): an eccentric eclipsing binary at 110.7348 d?) |
| 75.31612 d | 280.6 | 1.95 | 7.227 | 18 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, 13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (158 and 400 ppm): an eclipsing binary at 150.6322 d?) |
| 88.5809 d | 283.1 | 2.2 | 6.955 | 14 | alias (inconsistent depths: χ²/dof 6.7) |
| 85.21575 d | 245.9 | 2.6 | 6.904 | 16 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 15.2; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (380 and 141 ppm): an eclipsing binary at 170.4315 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-757 b subtracted; 492,367 points over 5594.7 d, white noise 302.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.51087 d | 419.5 | 1.77 | 8.47 | 13 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 10, 12.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (188 and 741 ppm): an eclipsing binary at 185.0217 d?) |
| 55.36702 d | 337.7 | 1.27 | 8.023 | 14 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 17, 13.2σ; another planet's transit or a gap's edge?); odd/even transits offset by -21.4 min (3.4σ): an eccentric eclipsing binary at 110.7340 d?) |
| 75.31624 d | 273.6 | 2.11 | 7.282 | 19 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 12, 13.1σ; another planet's transit or a gap's edge?)) |
| 79.98793 d | 320.4 | 1.44 | 6.959 | 15 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ (192 and 501 ppm): an eclipsing binary at 159.9759 d?) |
| 48.96667 d | 253.4 | 1.51 | 6.88 | 26 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 19, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (423 and 123 ppm): an eclipsing binary at 97.9333 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

