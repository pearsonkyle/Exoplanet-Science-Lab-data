# Kepler-514

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405717552 | 13 | 30 min, 2 min | 163,877 | 2458683 to 2460559 |
| Kepler | kplr011905011 | 28 | 29 min, 59 s | 939,167 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 13 sectors; 5-95 % range 2.59 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 14.42 mmag (an upper bound).

## Kepler-514 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 4.8) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 35.4) | — | 0.01152 +0.00038 −0.00042 | 85.58 +1.13 −1.02 | 0.772 +0.061 −0.105 | 9.98 +1.62 −1.21 | 2.839 +0.065 −0.052 | 133 +9 −10 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455689.14724 ± 0.00254, P 5.6517947 ± 0.0000339 d, 118 ppm in the fold.

Kepler fit: 88 of 175 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 1559 m/s, mass < 16.68 M Jup (95%), e held.

![Kepler-514 b folded, Kepler](figures/Kepler-514_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-514 b subtracted; 163,004 points over 1875.82 d, white noise 2638 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.76144 d | 1676 | 4.77 | 8.162 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 61.8741 d | 1122 | 5.66 | 8.067 | 5 | alias (single event: one transit carries 54% of the SNR²) |
| 92.81139 d | 1162 | 5.6 | 7.988 | 4 | alias (single event: one transit carries 55% of the SNR²) |
| 91.60123 d | 1211 | 5.66 | 7.841 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 74.24424 d | 1148 | 5.67 | 7.738 | 3 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-514 b subtracted; 936,400 points over 1470.42 d, white noise 381.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31705 d | 40.91 | 3.94 | 6.645 | 37 | candidate |
| 67.20517 d | 63.23 | 3.55 | 6.098 | 14 | alias (one transit deviates (epoch 17, 4.2σ; another planet's transit or a gap's edge?)) |
| 99.06454 d | 90.08 | 2.54 | 5.996 | 9 | candidate |
| 64.97966 d | 52.13 | 4.51 | 5.957 | 16 | candidate |
| 2.545369 d | 18.42 | 1.06 | 5.423 | 269 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-514 b subtracted; 1,099,757 points over 5605.67 d, white noise 408.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31682 d | 41.1 | 3.95 | 6.862 | 45 | candidate |
| 56.70008 d | 75.12 | 1.97 | 6.243 | 22 | candidate (single event: one transit carries 59% of the SNR²) |
| 25.71424 d | 34.25 | 4.23 | 6.044 | 47 | alias |
| 67.20334 d | 57.09 | 3.85 | 5.888 | 19 | candidate |
| 19.64265 d | 26.65 | 4.34 | 5.524 | 68 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

