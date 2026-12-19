# Kepler-1713

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158432813 | 11 | 30 min, 2 min, 10 min | 162,174 | 2458683 to 2460559 |
| Kepler | kplr007670943 | 40 | 29 min, 59 s | 1,448,883 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.249 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1713 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 39.5) | — | 0.00906 +0.00018 −0.00019 | 89.65 +0.23 −0.34 | 0.131 +0.123 −0.087 | 21.74 +0.36 −0.50 | 6.303 +0.085 −0.077 | 82 +3 −3 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455684.52104 ± 0.00556, P 18.0116769 ± 0.000236 d, 81.1 ppm in the fold.

Kepler fit: 34 of 68 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 699.3 m/s, mass < 10.89 M Jup (95%), e held.

![Kepler-1713 b folded, Kepler](figures/Kepler-1713_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1713 b subtracted; 161,469 points over 1875.82 d, white noise 1324 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.90929 d | 802.8 | 4.81 | 8.392 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 20, 2.8σ; another planet's transit or a gap's edge?)) |
| 78.72238 d | 827.2 | 4.43 | 8.285 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 22, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (408 and 1254 ppm): an eclipsing binary at 157.4448 d?) |
| 98.19396 d | 420.2 | 9.42 | 8.04 | 3 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 18, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (261 and 781 ppm): an eclipsing binary at 196.3879 d?) |
| 65.63221 d | 771.8 | 4.81 | 8.017 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 94.30557 d | 865.1 | 4.07 | 8.011 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (1306 and 403 ppm): an eclipsing binary at 188.6111 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1713 b subtracted; 1,442,358 points over 1470.43 d, white noise 184 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.6497 d | 47.22 | 3.63 | 8.545 | 16 | threshold (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 1, 10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (70 and 19 ppm): an eclipsing binary at 141.2994 d?) |
| 58.01933 d | 38.58 | 3.88 | 8.064 | 22 | threshold (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, 10.5σ; another planet's transit or a gap's edge?)) |
| 59.22811 d | 31.28 | 6.06 | 7.982 | 21 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 9.6; odd/even depths differ by 4.4σ; odd/even depths differ by 4.0σ (15 and 47 ppm): an eclipsing binary at 118.4562 d?) |
| 67.68434 d | 36.36 | 5.34 | 7.945 | 17 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 14.4; odd/even depths differ by 6.1σ; odd/even depths differ by 5.5σ (62 and 12 ppm): an eclipsing binary at 135.3687 d?) |
| 96.09786 d | 42.04 | 4.99 | 7.757 | 13 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1713 b subtracted; 1,604,483 points over 5605.67 d, white noise 185.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.64974 d | 50.15 | 3.34 | 9.186 | 18 | threshold (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 1, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (73 and 21 ppm): an eclipsing binary at 141.2995 d?) |
| 67.68363 d | 36.34 | 5.38 | 8.657 | 22 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 13.0; odd/even depths differ by 6.4σ; odd/even depths differ by 5.9σ (61 and 12 ppm): an eclipsing binary at 135.3673 d?) |
| 58.01876 d | 40.71 | 3.58 | 8.584 | 26 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, 11.3σ; another planet's transit or a gap's edge?)) |
| 59.22832 d | 31.62 | 5.73 | 8.56 | 27 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 9.3; odd/even depths differ by 4.9σ; odd/even depths differ by 4.7σ (13 and 48 ppm): an eclipsing binary at 118.4566 d?) |
| 96.09624 d | 41.71 | 4.99 | 8.269 | 17 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.1σ (56 and 25 ppm): an eclipsing binary at 192.1925 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

