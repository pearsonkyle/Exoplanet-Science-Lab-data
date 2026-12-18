# TOI-1279

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 224297258 | 8 | 2 min | 115,388 | 2458711 to 2460395 |

## TOI-1279 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | 14 | 7.51 | 0.03113 +0.00066 −0.00070 | 88.26 +0.16 −0.14 | 0.654 +0.034 −0.038 | 21.57 +0.75 −0.67 | 2.707 +0.059 −0.045 | 969 +41 −43 | ok, 14 windows |

**All missions on one line:** 14 times over 4.6 yr; T0 2459496.227469 ± 0.004130, P 9.61420419 ± 7.2e-5 d; χ²ᵣ 11.76, scatter 21.51 min (median error 7.51 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 756.7 d, half-amplitude 48.6 ± 13.2 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000743 (near the sampling: an alias is possible).

![O − C of TOI-1279 b](figures/TOI-1279_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 251.7 m/s, mass < 2.427 M Jup (95%), e held. The catalogue: K 3.5 m/s, 0.03335133 M Jup, e 0.

![TOI-1279 b folded, TESS](figures/TOI-1279_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1279 b subtracted; 114,936 points over 1683.38 d, white noise 1009 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.02122 d | 631.7 | 2.38 | 6.077 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 95.90948 d | 631.6 | 2.38 | 6.077 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 3.912645 d | 228.2 | 0.629 | 5.361 | 40 | candidate |
| 11.26045 d | 240.5 | 1.48 | 5.294 | 15 | candidate |
| 6.240522 d | 207.4 | 1.16 | 5.109 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

