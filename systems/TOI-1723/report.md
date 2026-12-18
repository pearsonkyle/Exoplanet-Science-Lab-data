# TOI-1723

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 71431780 | 5 | 2 min | 74,761 | 2458843 to 2460340 |

## TOI-1723 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 3.06 | 0.02842 +0.00051 −0.00052 | 88.85 +0.30 −0.29 | 0.460 +0.085 −0.103 | 22.96 +1.17 −1.25 | 4.203 +0.037 −0.035 | 808 +29 −29 | ok, 8 windows |

**All missions on one line:** 8 times over 4.1 yr; T0 2459442.963563 ± 0.001010, P 13.72700431 ± 2.0e-5 d; χ²ᵣ 2.554, scatter 7.834 min (median error 3.06 min). No flag.

Period change (not significant): -1813 ± 14600 ms/yr (ΔBIC 2.04).

![O − C of TOI-1723 b](figures/TOI-1723_b_oc.svg)

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 140.3 m/s, mass < 1.753 M Jup (95%), e held. The catalogue: K 2.7 m/s, 0.03272206 M Jup, e 0.

![TOI-1723 b folded, TESS](figures/TOI-1723_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1723 b subtracted; 74,427 points over 1497.02 d, white noise 646.3 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.23285 d | 225.9 | 4.34 | 6.754 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 14.10129 d | 231.5 | 2.76 | 6.638 | 7 | residue |
| 33.00095 d | 166.6 | 5.04 | 6.425 | 5 | candidate (one transit deviates (epoch 22, -2.7σ; another planet's transit or a gap's edge?)) |
| 13.68626 d | 125.6 | 4.67 | 6.121 | 9 | residue |
| 7.97653 d | 111.9 | 3.6 | 5.706 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

