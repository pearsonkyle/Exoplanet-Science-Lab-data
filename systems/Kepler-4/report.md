# Kepler-4

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350814622 | 12 | 30 min, 2 min | 147,724 | 2458683 to 2460559 |
| Kepler | kplr011853905 | 32 | 29 min, 59 s | 1,218,471 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 12 sectors; 5-95 % range 2.637 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 3.18 mmag (an upper bound).

## Kepler-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 87 | folded (SNR 18.6) | — | 0.02490 +0.00072 −0.00079 | 88.79 +0.85 −1.22 | 0.130 +0.125 −0.092 | 6.15 +0.13 −0.17 | 4.048 +0.090 −0.063 | 620 +37 −39 | ok, 86 windows |
| Kepler | 327 | 326 | 2.36 | 0.02457 +0.00018 −0.00015 | 88.36 +1.09 −1.10 | 0.179 +0.113 −0.118 | 6.29 +0.08 −0.17 | 3.961 +0.013 −0.014 | 604 +9 −8 | ok, 47 windows |

TESS: too shallow to time transit by transit; all 105 transits folded at one period: T0 2459622.86226 ± 0.0037, P 3.2136718 ± 0.000022 d, 602 ppm in the fold.

Kepler fit: 47 of 326 windows fitted (one in 7), to keep the fit under 60000 points.

**All missions on one line:** 326 times over 4.0 yr; T0 2455576.850053 ± 0.000091, P 3.21367018 ± 8.3e-7 d; χ²ᵣ 1.13, scatter 2.966 min (median error 2.36 min). No flag.

No period stands out in the O − C.

Period change (not significant): -103 ± 141 ms/yr (ΔBIC 5.187).

![O − C of Kepler-4 b](figures/Kepler-4_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 848.8 m/s, mass < 6.769 M Jup (95%), e held. The catalogue: K 9.3 m/s, 0.077 M Jup, e 0.

![Kepler-4 b folded, TESS](figures/Kepler-4_b_tess_fold.svg)

![Kepler-4 b folded, Kepler](figures/Kepler-4_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-4 b subtracted; 146,967 points over 1875.82 d, white noise 2638 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.71303 d | 1276 | 8.3 | 8.758 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 11, 2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (1820 and 752 ppm): an eclipsing binary at 189.4261 d?) |
| 83.40872 d | 1070 | 6.45 | 8.381 | 3 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 21, -4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 4.8σ (322 and 1584 ppm): an eclipsing binary at 166.8174 d?) |
| 91.28316 d | 1207 | 9.02 | 8.341 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 3, -2.9σ; another planet's transit or a gap's edge?)) |
| 87.28291 d | 938.7 | 9.02 | 8.313 | 3 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 12, 4.1σ; another planet's transit or a gap's edge?)) |
| 69.30958 d | 1003 | 7 | 7.499 | 3 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, -4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-4 b subtracted; 1,215,145 points over 1470.42 d, white noise 402.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.213596 d | 20.28 | 6.79 | 13.32 | 328 | residue (inconsistent depths: χ²/dof 2.1) |
| 94.74656 d | 91.29 | 5.75 | 9.829 | 11 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 28.9; odd/even depths differ by 6.5σ; odd/even depths differ by 6.3σ (138 and 15 ppm): an eclipsing binary at 189.4931 d?) |
| 6.427318 d | 19.91 | 7.41 | 9.735 | 165 | residue (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.505, 82% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 79.35018 d | 86.17 | 5.5 | 9.586 | 12 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (124 and 46 ppm): an eclipsing binary at 158.7004 d?) |
| 1.606832 d | 9.687 | 7.57 | 9.566 | 655 | residue (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 9.2σ; odd/even depths differ by 8.5σ (19 and 2 ppm): an eclipsing binary at 3.2137 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-4 b subtracted; 1,362,689 points over 5605.67 d, white noise 415 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.213671 d | 20.59 | 6.36 | 13.65 | 416 | residue (inconsistent depths: χ²/dof 3.9) |
| 97.28274 d | 91.87 | 6.32 | 10.06 | 11 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 15.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (133 and 28 ppm): an eclipsing binary at 194.5655 d?) |
| 94.74253 d | 110.1 | 3.84 | 9.941 | 13 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 24.1; odd/even depths differ by 7.7σ; odd/even depths differ by 6.9σ (174 and 14 ppm): an eclipsing binary at 189.4851 d?) |
| 85.97512 d | 70.03 | 7.92 | 9.597 | 15 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.6σ (126 and 29 ppm): an eclipsing binary at 171.9502 d?) |
| 75.85813 d | 81.78 | 4.57 | 9.452 | 18 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 19.0; odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (143 and 25 ppm): an eclipsing binary at 151.7163 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

