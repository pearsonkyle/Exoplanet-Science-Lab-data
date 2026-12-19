# Kepler-21

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121214185 | 7 | 2 min | 119,362 | 2458683 to 2460533 |
| Kepler | kplr003632418 | 42 | 29 min, 59 s | 1,580,529 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 0.5414 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-21 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | not recovered (fold SNR 4.79) | — | — | — | — | — | — | — | not run |
| Kepler | 439 | folded (SNR 37.9) | — | 0.00846 +0.00028 −0.00034 | 82.59 +0.85 −0.77 | 0.626 +0.045 −0.056 | 4.84 +0.17 −0.16 | 3.519 +0.121 −0.104 | 72 +5 −6 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 473 transits folded at one period: T0 2455690.00288 ± 0.00302, P 2.7858193 ± 0.0000198 d, 60.9 ppm in the fold.

Kepler fit: 63 of 440 windows fitted (one in 7), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (93 velocities: HARPN HARPN · DRS 3.3.12, 93; left out as too coarse for this planet: Gaia RVS): K 3.95 +1.00 −0.98 m/s, mass 0.0330 +0.0077 −0.0079 M Jup (10.5 M⊕), e 0.294 +0.082 −0.118, ω 142.5 +24.6 −300.9°. The catalogue: K 2.7 m/s, 0.02359764 M Jup, e 0.

![Kepler-21 b folded, Kepler](figures/Kepler-21_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-21 b subtracted; 118,812 points over 1849.78 d, white noise 420.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.56955 d | 203.6 | 6.98 | 7.533 | 4 | candidate |
| 76.66763 d | 284.4 | 6.42 | 7.53 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 28.58496 d | 301 | 2.76 | 7.393 | 4 | candidate |
| 58.38544 d | 286.8 | 4.99 | 7.122 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 75.67526 d | 188.9 | 8.98 | 6.752 | 4 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-21 b subtracted; 1,574,169 points over 1470.43 d, white noise 57.18 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.91874 d | 68.72 | 4.54 | 7.405 | 12 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 9.7) |
| 47.45429 d | 49.86 | 3.29 | 7.29 | 25 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 6.1) |
| 39.55547 d | 42.41 | 2.83 | 6.895 | 32 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 6.9) |
| 79.07807 d | 41.59 | 9.09 | 6.545 | 16 | alias (inconsistent depths: χ²/dof 6.6) |
| 79.57199 d | 42.95 | 8.38 | 6.375 | 15 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 14, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-21 b subtracted; 1,693,785 points over 5579.6 d, white noise 57.79 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.4542 d | 49.53 | 3.3 | 7.498 | 27 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 6.0; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (31 and 72 ppm): an eclipsing binary at 94.9084 d?) |
| 79.10428 d | 50.56 | 4.63 | 6.681 | 18 | alias (inconsistent depths: χ²/dof 9.4; odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (24 and 72 ppm): an eclipsing binary at 158.2086 d?) |
| 83.83902 d | 33.83 | 14.1 | 6.519 | 18 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 14, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (11 and 61 ppm): an eclipsing binary at 167.6780 d?) |
| 59.33412 d | 39.54 | 5.4 | 6.468 | 26 | alias (inconsistent depths: χ²/dof 5.8; odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (67 and 13 ppm): an eclipsing binary at 118.6682 d?) |
| 4.2811 d | 11.96 | 3.86 | 6.417 | 323 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

