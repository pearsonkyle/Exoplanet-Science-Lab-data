# TOI-1451

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417931607 | 7 | 2 min | 116,639 | 2458683 to 2460367 |

## TOI-1451 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 4.8 | 0.02506 +0.00057 −0.00060 | 88.34 +0.09 −0.09 | 0.785 +0.017 −0.018 | 27.00 +0.93 −0.85 | 3.083 +0.044 −0.045 | 628 +29 −30 | ok, 11 windows |

**All missions on one line:** 11 times over 4.6 yr; T0 2459438.519168 ± 0.001080, P 16.53794938 ± 3.0e-5 d; χ²ᵣ 0.8011, scatter 8.03 min (median error 4.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1271 ± 3750 ms/yr (ΔBIC 2.283).

![O − C of TOI-1451 b](figures/TOI-1451_b_oc.svg)

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 188.8 m/s, mass < 2.418 M Jup (95%), e held. The catalogue: K 3.82 m/s, 0.04782455 M Jup, e 0.

![TOI-1451 b folded, TESS](figures/TOI-1451_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1451 b subtracted; 116,193 points over 1684.09 d, white noise 624.8 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.79281 d | 484.5 | 5.84 | 11.02 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 76.19136 d | 313.1 | 5.83 | 9.486 | 3 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 3, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.3σ (100 and 461 ppm): an eclipsing binary at 152.3827 d?) |
| 94.52474 d | 380.1 | 5.84 | 9.452 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 58.07701 d | 405.7 | 5.84 | 9.436 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 84.47566 d | 404.3 | 5.84 | 9.42 | 2 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

