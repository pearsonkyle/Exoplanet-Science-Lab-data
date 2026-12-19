# Kepler-880

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351803495 | 9 | 30 min, 2 min | 119,539 | 2458683 to 2460533 |
| Kepler | kplr007869917 | 34 | 29 min, 59 s | 1,077,370 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.702 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 28.61 mmag (an upper bound).

## Kepler-880 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 4.46) | — | — | — | — | — | — | — | not run |
| Kepler | 173 | folded (SNR 17.7) | — | 0.01440 +0.00074 −0.00084 | 87.99 +1.04 −0.77 | 0.431 +0.140 −0.217 | 12.26 +0.69 −0.64 | 4.397 +0.238 −0.259 | 207 +22 −23 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 180 transits folded at one period: T0 2455691.73648 ± 0.00369, P 7.7146598 ± 0.0000671 d, 202 ppm in the fold.

Kepler fit: 57 of 170 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 1848 m/s, mass < 23.69 M Jup (95%), e held.

![Kepler-880 b folded, Kepler](figures/Kepler-880_b_kepler_fold.svg)

## Kepler-880 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 109 | not recovered (fold SNR 5.86) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.86; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-880 b, Kepler-880 c subtracted; 119,000 points over 1849.75 d, white noise 2685 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.62822 d | 1385 | 3.85 | 7.096 | 3 | alias (single event: one transit carries 73% of the SNR²) |
| 90.9395 d | 1208 | 4.93 | 6.979 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 72.7516 d | 1208 | 4.93 | 6.979 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 97.00233 d | 1608 | 3.83 | 6.952 | 3 | alias (single event: one transit carries 80% of the SNR²) |
| 64.55753 d | 2068 | 2.14 | 6.776 | 2 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-880 b, Kepler-880 c subtracted; 1,067,941 points over 1470.43 d, white noise 340.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.799729 d | 25.23 | 8.66 | 6.001 | 727 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.888275 d | 18.63 | 7.57 | 5.925 | 1459 | alias (inconsistent depths: χ²/dof 1.2) |
| 1.741228 d | 23.98 | 8.97 | 5.883 | 746 | alias (one transit deviates (epoch 125, -4.0σ; another planet's transit or a gap's edge?)) |
| 3.599159 d | 34.04 | 8.69 | 5.699 | 361 | alias |
| 1.776565 d | 23.31 | 8.3 | 5.448 | 734 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-880 b, Kepler-880 c subtracted; 1,185,642 points over 5579.6 d, white noise 349.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.799565 d | 28.81 | 5.82 | 6.477 | 845 | alias (inconsistent depths: χ²/dof 1.3) |
| 3.599105 d | 36.73 | 7.29 | 6.253 | 424 | alias |
| 0.8838638 d | 20.82 | 4.67 | 6.181 | 1702 | alias (inconsistent depths: χ²/dof 1.1) |
| 1.741159 d | 26.52 | 5.76 | 6.014 | 873 | alias (inconsistent depths: χ²/dof 1.2) |
| 1.776465 d | 25.72 | 5.8 | 5.791 | 850 | variability |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

