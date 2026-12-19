# Kepler-522

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158657354 | 10 | 30 min, 2 min | 159,202 | 2458683 to 2460559 |
| Kepler | kplr008156120 | 40 | 29 min, 59 s | 1,414,682 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 3.268 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 62.62 mmag (an upper bound).

## Kepler-522 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | folded (SNR 8.37) | — | 0.03095 +0.00183 −0.00197 | 89.68 +0.22 −0.32 | 0.178 +0.171 −0.124 | 31.57 +1.34 −1.21 | 9.394 +0.380 −0.497 | 958 +117 −118 | ok, 6 windows |
| Kepler | 32 | folded (SNR 28.9) | — | 0.02931 +0.00063 −0.00059 | 89.79 +0.15 −0.20 | 0.110 +0.101 −0.078 | 29.87 +0.51 −0.57 | 10.065 +0.154 −0.148 | 859 +37 −34 | ok, 32 windows |

TESS: too shallow to time transit by transit; all 11 transits folded at one period: T0 2459637.97627 ± 0.0126, P 38.5842935 ± 0.000895 d, 948 ppm in the fold.

Kepler: too shallow to time transit by transit; all 37 transits folded at one period: T0 2455702.35066 ± 0.00878, P 38.5846095 ± 0.000798 d, 920 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 1619 m/s, mass < 34.28 M Jup (95%), e held.

![Kepler-522 b folded, TESS](figures/Kepler-522_b_tess_fold.svg)

![Kepler-522 b folded, Kepler](figures/Kepler-522_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-522 b subtracted; 158,540 points over 1875.82 d, white noise 2865 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.69712 d | 2184 | 2.27 | 6.136 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 7.894723 d | 529.4 | 1.83 | 5.53 | 29 | candidate |
| 32.77501 d | 905.9 | 2.49 | 5.173 | 7 | candidate (single event: one transit carries 63% of the SNR²) |
| 4.253709 d | 427.1 | 1.17 | 5.11 | 55 | candidate |
| 21.53527 d | 560.2 | 4.04 | 4.968 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-522 b subtracted; 1,409,995 points over 1470.43 d, white noise 343.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.840349 d | 54 | 22.3 | 7.146 | 269 | threshold (inconsistent depths: χ²/dof 1.8) |
| 2.588403 d | 36.7 | 25.3 | 7.061 | 502 | alias (inconsistent depths: χ²/dof 1.6) |
| 2.469298 d | 38 | 19.2 | 6.524 | 526 | alias (inconsistent depths: χ²/dof 1.6) |
| 19.35532 d | 98.55 | 21.2 | 6.435 | 70 | alias (inconsistent depths: χ²/dof 2.4) |
| 63.54903 d | 175 | 22.5 | 6.353 | 20 | candidate (one transit deviates (epoch 7, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-522 b subtracted; 1,569,185 points over 5605.67 d, white noise 346.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.69585 d | 234.5 | 17.7 | 6.992 | 16 | alias |
| 19.35562 d | 115.6 | 14.2 | 6.947 | 83 | alias (inconsistent depths: χ²/dof 2.6) |
| 2.558505 d | 53.82 | 4.87 | 6.38 | 588 | alias (one transit deviates (epoch 172, 6.4σ; another planet's transit or a gap's edge?)) |
| 24.54744 d | 112.8 | 15.4 | 6.373 | 66 | candidate (one transit deviates (epoch 32, 4.0σ; another planet's transit or a gap's edge?)) |
| 4.839216 d | 67.22 | 8.98 | 6.369 | 322 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

