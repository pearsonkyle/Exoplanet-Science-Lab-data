# Kepler-506

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120317234 | 9 | 30 min, 2 min | 125,229 | 2458683 to 2460533 |
| Kepler | kplr005514383 | 31 | 29 min, 59 s | 1,148,862 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.519 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-506 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | folded (SNR 14.6) | — | 0.02454 +0.00106 −0.00100 | 86.36 +0.19 −0.20 | 0.844 +0.018 −0.020 | 13.30 +0.48 −0.47 | 2.300 +0.079 −0.073 | 602 +53 −48 | ok, 31 windows |
| Kepler | 142 | 140 | 1.48 | 0.02363 +0.00021 −0.00021 | 86.29 +0.13 −0.14 | 0.863 +0.008 −0.009 | 13.34 +0.35 −0.37 | 2.175 +0.014 −0.011 | 558 +10 −10 | ok, 70 windows |

TESS: too shallow to time transit by transit; all 40 transits folded at one period: T0 2459610.65949 ± 0.00192, P 6.8834086 ± 0.0000248 d, 503 ppm in the fold.

Kepler fit: 70 of 140 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 140 times over 3.9 yr; T0 2455797.254201 ± 0.000099, P 6.88340588 ± 1.7e-6 d; χ²ᵣ 1.24, scatter 4.328 min (median error 1.48 min). No flag.

No period stands out in the O − C.

Period change (not significant): 217.6 ± 298 ms/yr (ΔBIC 4.282).

![O − C of Kepler-506 b](figures/Kepler-506_b_oc.svg)

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 666 m/s, mass < 7.054 M Jup (95%), e held.

![Kepler-506 b folded, TESS](figures/Kepler-506_b_tess_fold.svg)

![Kepler-506 b folded, Kepler](figures/Kepler-506_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-506 b subtracted; 124,664 points over 1849.75 d, white noise 1262 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.25285 d | 1177 | 1.44 | 7.114 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 31.62634 d | 761.5 | 1.18 | 6.811 | 4 | candidate (single event: one transit carries 56% of the SNR²; odd/even depths differ by 3.4σ; odd/even depths differ by 3.7σ (1270 and 427 ppm): an eclipsing binary at 63.2527 d?) |
| 41.25014 d | 559.2 | 2.17 | 6.76 | 6 | candidate (single event: one transit carries 57% of the SNR²) |
| 77.97462 d | 929.9 | 1.83 | 6.626 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 75.62526 d | 697.1 | 2 | 6.597 | 4 | candidate (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-506 b subtracted; 1,144,545 points over 1437.39 d, white noise 189.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.952893 d | 12.92 | 20.6 | 7.61 | 267 | alias |
| 37.86572 d | 52.74 | 7.78 | 6.342 | 28 | residue (one transit deviates (epoch 17, 3.8σ; another planet's transit or a gap's edge?)) |
| 88.52093 d | 76.86 | 8.01 | 5.696 | 11 | candidate (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 6, 4.2σ; another planet's transit or a gap's edge?)) |
| 18.93513 d | 27.08 | 11.6 | 5.466 | 55 | residue (inconsistent depths: χ²/dof 2.8; odd/even depths differ by 4.0σ; odd/even depths differ by 3.2σ (14 and 46 ppm): an eclipsing binary at 37.8703 d?) |
| 99.77458 d | 57.68 | 9.87 | 4.628 | 10 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 6, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-506 b subtracted; 1,269,379 points over 5579.6 d, white noise 191.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.86287 d | 48.63 | 11.6 | 8.542 | 33 | threshold (inconsistent depths: χ²/dof 3.7; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (65 and 30 ppm): an eclipsing binary at 75.7257 d?) |
| 67.43892 d | 58.53 | 11.8 | 7.197 | 18 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 12, 5.6σ; another planet's transit or a gap's edge?)) |
| 3.950404 d | 15.51 | 5.49 | 6.184 | 312 | alias |
| 65.27803 d | 54.22 | 9.33 | 6.166 | 22 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 9, 5.8σ; another planet's transit or a gap's edge?)) |
| 88.59598 d | 64.13 | 6.77 | 5.454 | 13 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 7.7; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (27 and 102 ppm): an eclipsing binary at 177.1920 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

