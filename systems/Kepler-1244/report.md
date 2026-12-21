# Kepler-1244

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123447592 | 12 | 2 min | 202,159 | 2458683 to 2460559 |
| Kepler | kplr009753154 | 28 | 29 min, 59 s | 680,824 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 12 sectors; 5-95 % range 3.067 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1244 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |
| Kepler | 340 | folded (SNR 10.5) | — | 0.00708 +0.00083 −0.00085 | 80.64 +1.20 −1.19 | 0.808 +0.054 −0.082 | 4.92 +0.31 −0.29 | 3.520 +0.480 −0.389 | 50 +12 −11 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 364 transits folded at one period: T0 2455687.54870 ± 0.00286, P 3.7042871 ± 0.0000251 d, 49 ppm in the fold.

Kepler fit: 113 of 339 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 2339 m/s, mass < 24.53 M Jup (95%), e held.

![Kepler-1244 b folded, Kepler](figures/Kepler-1244_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1244 b subtracted; 201,266 points over 1875.85 d, white noise 3321 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.27063 d | 1214 | 6.66 | 7.942 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 91.64771 d | 1748 | 4.38 | 7.715 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 88.61317 d | 1701 | 4.38 | 7.126 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 74.80477 d | 947.9 | 4.32 | 6.659 | 5 | alias (one transit deviates (epoch 22, 2.5σ; another planet's transit or a gap's edge?)) |
| 45.94887 d | 846.4 | 4.39 | 6.507 | 6 | candidate (one transit deviates (epoch 36, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.6σ (1872 and 661 ppm): an eclipsing binary at 91.8977 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1244 b subtracted; 678,315 points over 1470.43 d, white noise 89.48 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.464317 d | 26.23 | 8.02 | 5.565 | 196 | alias |
| 4.609134 d | 34.58 | 1.17 | 5.423 | 168 | alias |
| 1.110996 d | 12.23 | 4.46 | 5.23 | 1135 | variability |
| 4.443716 d | 22.83 | 5.31 | 5.19 | 287 | candidate |
| 1.105159 d | 11.51 | 4.83 | 5.034 | 1141 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1244 b subtracted; 879,581 points over 5605.67 d, white noise 430.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.89597 d | 80.09 | 14.3 | 6.55 | 16 | candidate |
| 6.464315 d | 26.04 | 8.02 | 6.089 | 241 | alias |
| 1.110953 d | 13.2 | 3.76 | 5.776 | 1394 | alias |
| 4.443729 d | 22.77 | 5.31 | 5.62 | 351 | alias |
| 1.082972 d | 14.69 | 1.62 | 5.373 | 1415 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

