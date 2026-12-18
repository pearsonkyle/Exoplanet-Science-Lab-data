# TOI-1180

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158002130 | 16 | 2 min, 30 min | 247,070 | 2458683 to 2460480 |

## TOI-1180 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | 38 | 3.78 | 0.03804 +0.00076 −0.00075 | 88.89 +0.31 −0.27 | 0.480 +0.081 −0.113 | 24.84 +1.35 −1.36 | 2.747 +0.026 −0.024 | 1447 +59 −56 | ok, 38 windows |

**All missions on one line:** 38 times over 4.9 yr; T0 2459582.230459 ± 0.000419, P 9.68675744 ± 6.8e-6 d; χ²ᵣ 0.545, scatter 3.35 min (median error 3.78 min). No flag.

No period stands out in the O − C.

Period change (not significant): 724.2 ± 871 ms/yr (ΔBIC 2.946).

![O − C of TOI-1180 b](figures/TOI-1180_b_oc.svg)

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 588 m/s, mass < 5.222 M Jup (95%), e held. The catalogue: K 3.6 m/s, 0.03146352 M Jup, e 0.

![TOI-1180 b folded, TESS](figures/TOI-1180_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1180 b subtracted; 246,124 points over 1796.28 d, white noise 1079 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.4202 d | 436.1 | 2.26 | 6.52 | 5 | alias (one transit deviates (epoch 15, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (229 and 803 ppm): an eclipsing binary at 156.8404 d?) |
| 99.88554 d | 548.9 | 3.29 | 6.336 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 23.33264 d | 206.2 | 1.73 | 5.231 | 19 | candidate |
| 26.13721 d | 188 | 2.19 | 4.908 | 16 | candidate (one transit deviates (epoch 68, 3.9σ; another planet's transit or a gap's edge?)) |
| 16.66758 d | 252.2 | 0.71 | 4.786 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

