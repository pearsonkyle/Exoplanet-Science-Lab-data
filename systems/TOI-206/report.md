# TOI-206

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 55650590 | 44 | 2 min | 682,431 | 2458327 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 13 d in 1 of 44 sectors (not reliable); longer than one sector can show twice; 5-95 % range 4.02 ppt. ZTF: none (south of its sky, or too bright).

## TOI-206 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1298 | folded (SNR 42.1) | — | 0.03399 +0.00089 −0.00095 | 84.47 +0.67 −0.60 | 0.655 +0.041 −0.055 | 6.80 +0.31 −0.30 | 0.668 +0.018 −0.017 | 1155 +61 −64 | ok, 432 windows |

TESS: too shallow to time transit by transit; all 1579 transits folded at one period: T0 2459686.98103 ± 0.00055, P 0.7363099 ± 5.16e-7 d, 1240 ppm in the fold.

TESS fit: 432 of 1294 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 2771 m/s, mass < 6.151 M Jup (95%), e held.

![TOI-206 b folded, TESS](figures/TOI-206_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-206 b subtracted; 679,504 points over 2718.52 d, white noise 4050 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.19569 d | 1909 | 0.739 | 6.549 | 11 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 11, 6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (3551 and 1099 ppm): an eclipsing binary at 146.3914 d?) |
| 95.18415 d | 1686 | 1.49 | 6.136 | 6 | candidate |
| 97.7017 d | 1922 | 0.692 | 5.938 | 10 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 8, 6.5σ; another planet's transit or a gap's edge?)) |
| 34.29878 d | 906.8 | 0.856 | 5.423 | 29 | candidate |
| 50.86626 d | 877.6 | 1.42 | 5.253 | 18 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 35, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

