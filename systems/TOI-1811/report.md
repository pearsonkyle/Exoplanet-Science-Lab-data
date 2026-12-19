# TOI-1811

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376524552 | 2 | 2 min | 29,522 | 2458900 to 2459664 |

## TOI-1811 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 0.646 | 0.13409 +0.00075 −0.00081 | 86.24 +0.12 −0.11 | 0.763 +0.012 −0.014 | 11.90 +0.18 −0.17 | 1.966 +0.016 −0.017 | 17981 +201 −217 | ok, 11 windows |

**All missions on one line:** 11 times over 2.1 yr; T0 2459267.465005 ± 0.000196, P 3.71306813 ± 2.0e-6 d; χ²ᵣ 2.107, scatter 0.8329 min (median error 0.646 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4036 ± 8490 ms/yr (ΔBIC 1.922).

![O − C of TOI-1811 b](figures/TOI-1811_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 697.7 m/s, mass < 4.619 M Jup (95%), e held. The catalogue: K 146 m/s, 0.972 M Jup, e 0.052.

![TOI-1811 b folded, TESS](figures/TOI-1811_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1811 b subtracted; 29,431 points over 764.24 d, white noise 1817 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.7586 d | 2161 | 1.04 | 8.496 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 23.37174 d | 1971 | 1.24 | 7.306 | 2 | candidate (single event: one transit carries 65% of the SNR²; odd/even depths differ by 3.5σ (1545 and 3928 ppm): an eclipsing binary at 46.7435 d?) |
| 1.743045 d | 438.7 | 1.8 | 7.271 | 24 | candidate (one transit deviates (epoch 424, -6.1σ; another planet's transit or a gap's edge?)) |
| 11.15931 d | 1359 | 1.01 | 6.778 | 4 | alias (single event: one transit carries 57% of the SNR²) |
| 7.931872 d | 580.2 | 2.98 | 6.664 | 7 | candidate (inconsistent depths: χ²/dof 6.8) |

![Periodogram, TESS](figures/residual_tess.svg)

