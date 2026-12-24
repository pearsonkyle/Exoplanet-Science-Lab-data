# Kepler-1721

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164527535 | 2 | 2 min | 30,645 | 2460480 to 2460559 |
| Kepler | kplr008934495 | 31 | 29 min, 59 s | 1,014,189 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 17.4 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.297 mmag (an upper bound). ZTF r: 7.929 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-1721 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.8) | — | — | — | — | — | — | — | not run |
| Kepler | 232 | folded (SNR 78.8) | — | 0.02664 +0.00049 −0.00037 | 89.29 +0.47 −0.59 | 0.179 +0.138 −0.118 | 14.28 +0.35 −0.45 | 2.473 +0.040 −0.037 | 710 +26 −20 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 254 transits folded at one period: T0 2455693.86523 ± 0.00206, P 4.5923851 ± 0.0000225 d, 798 ppm in the fold.

Kepler fit: 115 of 229 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1721 b folded, Kepler](figures/Kepler-1721_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1721 b subtracted; 30,467 points over 79.3175 d, white noise 17740 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.41405 d | 19510 | 0.791 | 6.715 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 21.31483 d | 17900 | 0.886 | 6.69 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 2.695145 d | 7623 | 0.403 | 5.349 | 16 | candidate |
| 2.365687 d | 7357 | 0.351 | 5.225 | 19 | candidate |
| 0.6760214 d | 3257 | 0.444 | 4.787 | 64 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1721 b subtracted; 1,011,318 points over 1459.46 d, white noise 1519 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.06205 d | 615.4 | 0.46 | 6.848 | 10 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 25, 12.9σ; another planet's transit or a gap's edge?)) |
| 91.51363 d | 311.5 | 1.84 | 6.699 | 13 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 15, 7.4σ; another planet's transit or a gap's edge?)) |
| 69.01229 d | 362.7 | 1.22 | 6.589 | 12 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 21, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.0σ (669 and 111 ppm): an eclipsing binary at 138.0246 d?) |
| 94.44083 d | 471.7 | 0.798 | 6.267 | 8 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 15, 9.9σ; another planet's transit or a gap's edge?)) |
| 78.25326 d | 286.4 | 2.06 | 6.08 | 12 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 18, 9.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1721 b subtracted; 1,042,255 points over 5594.69 d, white noise 1528 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.25311 d | 819.2 | 0.461 | 8.097 | 9 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 18, 12.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.0σ (314 and 1317 ppm): an eclipsing binary at 156.5062 d?) |
| 69.0127 d | 752.5 | 0.456 | 7.982 | 10 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 21, 13.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 5.1σ (1195 and 306 ppm): an eclipsing binary at 138.0254 d?) |
| 91.51366 d | 324.1 | 1.69 | 6.673 | 14 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 15, 7.5σ; another planet's transit or a gap's edge?)) |
| 72.58317 d | 302.7 | 1.29 | 5.553 | 12 | candidate (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 9.2; odd/even depths differ by 3.5σ; odd/even depths differ by 3.2σ (134 and 490 ppm): an eclipsing binary at 145.1663 d?) |
| 4.590254 d | 87.1 | 0.768 | 5.06 | 157 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

