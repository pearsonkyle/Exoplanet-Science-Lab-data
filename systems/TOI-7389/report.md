# TOI-7389

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 224603921 | 42 | 2 min, 3 min | 624,422 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 42 sectors; 5-95 % range 0.531 ppt. ZTF: none (south of its sky, or too bright).

## TOI-7389 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 10.3) | — | 0.00976 +0.00044 −0.00040 | 89.64 +0.26 −0.29 | 0.207 +0.152 −0.144 | 32.34 +1.09 −1.34 | 6.109 +0.161 −0.161 | 95 +9 −8 | ok, 39 windows |

TESS: too shallow to time transit by transit; all 47 transits folded at one period: T0 2459683.97094 ± 0.00636, P 26.3453220 ± 0.000293 d, 79.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 221.9 m/s, mass < 3.297 M Jup (95%), e held.

![TOI-7389 b folded, TESS](figures/TOI-7389_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-7389 b subtracted; 621,510 points over 1979.43 d, white noise 574.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.43365 d | 96.18 | 4.91 | 5.973 | 12 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 3, 6.0σ; another planet's transit or a gap's edge?)) |
| 86.4136 d | 149.4 | 2.69 | 5.558 | 9 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 3, 5.5σ; another planet's transit or a gap's edge?)) |
| 38.95483 d | 101.1 | 1.71 | 5.106 | 23 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 7, 6.7σ; another planet's transit or a gap's edge?)) |
| 41.23583 d | 80.76 | 2.58 | 4.871 | 22 | candidate (inconsistent depths: χ²/dof 5.3) |
| 77.37257 d | 76.41 | 5.19 | 4.82 | 12 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 14, 6.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

