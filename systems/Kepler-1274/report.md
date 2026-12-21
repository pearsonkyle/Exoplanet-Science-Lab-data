# Kepler-1274

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164781116 | 12 | 30 min, 2 min | 185,962 | 2458683 to 2460559 |
| Kepler | kplr009696358 | 26 | 29 min, 59 s | 612,204 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 12 sectors; 5-95 % range 1.929 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1274 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 14.4) | — | 0.00571 +0.00026 −0.00028 | 88.06 +1.30 −1.20 | 0.269 +0.160 −0.179 | 7.95 +0.26 −0.27 | 6.484 +0.266 −0.337 | 33 +3 −3 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455691.84570 ± 0.00563, P 6.9815592 ± 0.0000926 d, 31.5 ppm in the fold.

Kepler fit: 86 of 172 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 1355 m/s, mass < 16.64 M Jup (95%), e held.

![Kepler-1274 b folded, Kepler](figures/Kepler-1274_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1274 b subtracted; 185,224 points over 1875.82 d, white noise 2071 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.07715 d | 1152 | 5.86 | 8.35 | 3 | candidate (single event: one transit carries 81% of the SNR²) |
| 93.84537 d | 1466 | 3.82 | 8.13 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 17, 2.5σ; another planet's transit or a gap's edge?)) |
| 82.18603 d | 1001 | 4.54 | 7.51 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 19, 4.0σ; another planet's transit or a gap's edge?)) |
| 68.76025 d | 1075 | 4.53 | 7.459 | 3 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 23, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.1σ (1366 and 507 ppm): an eclipsing binary at 137.5205 d?) |
| 54.56793 d | 887.2 | 3.52 | 6.82 | 4 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 29, 4.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1274 b subtracted; 609,326 points over 1470.43 d, white noise 69.99 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.483773 d | 32.99 | 0.592 | 7.423 | 113 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 10.6) |
| 21.78195 d | 45.52 | 2.4 | 7.215 | 52 | threshold (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 67, 12.2σ; another planet's transit or a gap's edge?)) |
| 14.6527 d | 36.76 | 1.96 | 6.908 | 83 | candidate |
| 39.81803 d | 45.65 | 3.82 | 6.743 | 30 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 36, 8.4σ; another planet's transit or a gap's edge?)) |
| 6.124033 d | 16.6 | 4.08 | 6.482 | 202 | candidate (one transit deviates (epoch 233, 7.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1274 b subtracted; 794,821 points over 5605.67 d, white noise 273.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.83076 d | 47.87 | 6.61 | 7.69 | 21 | alias (inconsistent depths: χ²/dof 6.4) |
| 93.06083 d | 49.35 | 7.36 | 7.546 | 15 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 15, 6.0σ; another planet's transit or a gap's edge?)) |
| 21.78197 d | 43.5 | 2.43 | 7.475 | 64 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 67, 11.1σ; another planet's transit or a gap's edge?)) |
| 14.65269 d | 36.47 | 1.96 | 7.345 | 107 | alias (one transit deviates (epoch 73, 7.1σ; another planet's transit or a gap's edge?)) |
| 22.47817 d | 18.65 | 8.45 | 5.982 | 69 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

