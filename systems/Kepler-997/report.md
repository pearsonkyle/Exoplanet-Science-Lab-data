# Kepler-997

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299159378 | 12 | 30 min, 2 min | 165,239 | 2458683 to 2460559 |
| Kepler | kplr011758544 | 30 | 29 min, 59 s | 811,430 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 12 sectors; 5-95 % range 2.456 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 34.59 mmag (an upper bound).

## Kepler-997 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 103 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 466 | folded (SNR 31.2) | — | 0.00758 +0.00031 −0.00030 | 86.48 +1.91 −1.45 | 0.349 +0.124 −0.183 | 5.66 +0.23 −0.25 | 3.464 +0.116 −0.126 | 57 +5 −4 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 497 transits folded at one period: T0 2455688.28284 ± 0.00301, P 2.7073019 ± 0.0000192 d, 60.8 ppm in the fold.

Kepler fit: 116 of 464 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 926.9 m/s, mass < 7.272 M Jup (95%), e held.

![Kepler-997 b folded, Kepler](figures/Kepler-997_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-997 b subtracted; 164,455 points over 1875.82 d, white noise 2350 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.76949 d | 699.7 | 8.69 | 6.177 | 4 | candidate (single event: one transit carries 64% of the SNR²) |
| 73.11014 d | 598.8 | 7.26 | 6.12 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 95.84321 d | 643.7 | 8.04 | 5.915 | 4 | alias |
| 92.36772 d | 661.6 | 9.48 | 5.901 | 3 | alias |
| 17.59881 d | 482.9 | 2.69 | 5.859 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-997 b subtracted; 808,179 points over 1470.43 d, white noise 71.72 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.59696 d | 14.54 | 23.1 | 8.004 | 113 | candidate |
| 3.673836 d | 8.129 | 20.4 | 7.383 | 353 | threshold (inconsistent depths: χ²/dof 1.3) |
| 37.22494 d | 34.1 | 9.63 | 6.789 | 36 | alias (one transit deviates (epoch 36, 6.3σ; another planet's transit or a gap's edge?)) |
| 49.49902 d | 35.84 | 12 | 6.712 | 25 | candidate (inconsistent depths: χ²/dof 2.6) |
| 5.79819 d | 14.74 | 6.92 | 6.404 | 223 | alias (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-997 b subtracted; 973,005 points over 5605.67 d, white noise 321 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.24597 d | 102.7 | 2.68 | 7.99 | 15 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 12, 10.2σ; another planet's transit or a gap's edge?)) |
| 37.22371 d | 36.22 | 8.75 | 7.873 | 42 | candidate (inconsistent depths: χ²/dof 3.5) |
| 97.42365 d | 53.05 | 10.4 | 7.694 | 17 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 9.5; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (30 and 80 ppm): an eclipsing binary at 194.8473 d?) |
| 76.93549 d | 97.72 | 2.6 | 7.587 | 17 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 13, 10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (155 and 56 ppm): an eclipsing binary at 153.8710 d?) |
| 11.59652 d | 17.83 | 10.2 | 7.496 | 135 | candidate (one transit deviates (epoch 11, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

