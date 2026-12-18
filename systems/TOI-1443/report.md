# TOI-1443

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237232044 | 31 | 2 min | 461,600 | 2458683 to 2460663 |

## TOI-1443 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | 29 | 6.62 | 0.02848 +0.00047 −0.00042 | 89.54 +0.20 −0.13 | 0.332 +0.081 −0.139 | 41.69 +1.59 −1.41 | 4.197 +0.042 −0.031 | 811 +27 −24 | ok, 29 windows |

**All missions on one line:** 29 times over 5.3 yr; T0 2459729.035628 ± 0.000779, P 23.54069823 ± 3.0e-5 d; χ²ᵣ 0.7726, scatter 7.461 min (median error 6.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): -124.6 ± 3570 ms/yr (ΔBIC 3.366).

![O − C of TOI-1443 b](figures/TOI-1443_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 512.8 m/s, mass < 6.064 M Jup (95%), e held.

![TOI-1443 b folded, TESS](figures/TOI-1443_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1443 b subtracted; 459,431 points over 1979.44 d, white noise 976.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.84467 d | 410 | 2.64 | 7.992 | 6 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 19, 11.1σ; another planet's transit or a gap's edge?)) |
| 78.47946 d | 317.3 | 3.47 | 7.723 | 7 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 22, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (108 and 611 ppm): an eclipsing binary at 156.9589 d?) |
| 76.43487 d | 338.4 | 2.7 | 7.66 | 8 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 23, 11.6σ; another planet's transit or a gap's edge?)) |
| 96.41981 d | 444.6 | 2.25 | 7.519 | 5 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 18, 8.1σ; another planet's transit or a gap's edge?)) |
| 98.45883 d | 338.5 | 2.62 | 7.136 | 7 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 18, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (131 and 842 ppm): an eclipsing binary at 196.9177 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

