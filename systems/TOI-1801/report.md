# TOI-1801

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 119584412 | 2 | 2 min | 29,370 | 2458900 to 2459664 |

## TOI-1801 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 3.48 | 0.03494 +0.00104 −0.00108 | 89.63 +0.25 −0.26 | 0.195 +0.132 −0.131 | 30.58 +0.73 −0.99 | 2.692 +0.048 −0.048 | 1221 +74 −75 | ok, 4 windows |

**All missions on one line:** 4 times over 2.1 yr; T0 2459297.370085 ± 0.000771, P 10.64398342 ± 2.2e-5 d; χ²ᵣ 0.5354, scatter 1.76 min (median error 3.48 min). No flag.

![O − C of TOI-1801 b](figures/TOI-1801_b_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 453.3 m/s, mass < 3.26 M Jup (95%), e held. The catalogue: K 2.459 m/s, 0.01805377 M Jup, e 0.

![TOI-1801 b folded, TESS](figures/TOI-1801_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1801 b subtracted; 29,250 points over 764.358 d, white noise 1044 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.23817 d | 1277 | 0.916 | 7.878 | 3 | alias (single event: one transit carries 52% of the SNR²) |
| 9.222708 d | 752.9 | 0.996 | 6.734 | 5 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?)) |
| 7.166568 d | 842 | 0.495 | 6.383 | 7 | alias (single event: one transit carries 59% of the SNR²) |
| 5.291911 d | 565.3 | 0.825 | 6.242 | 9 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 5, 4.1σ; another planet's transit or a gap's edge?)) |
| 12.70067 d | 696.9 | 1.11 | 5.898 | 4 | candidate (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

