# TOI-1272

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417948359 | 5 | 2 min | 68,790 | 2458711 to 2460395 |

## TOI-1272 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 28 | 3.02 | 0.04850 +0.00070 −0.00084 | 86.40 +0.56 −0.55 | 0.482 +0.056 −0.062 | 11.27 +0.38 −0.40 | 1.524 +0.017 −0.016 | 2353 +68 −80 | ok, 28 windows |

**All missions on one line:** 28 times over 4.6 yr; T0 2459094.368603 ± 0.000359, P 3.31597633 ± 2.2e-6 d; χ²ᵣ 0.699, scatter 2.622 min (median error 3.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): -307.8 ± 341 ms/yr (ΔBIC 2.516).

![O − C of TOI-1272 b](figures/TOI-1272_b_oc.svg)

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 507.6 m/s, mass < 3.097 M Jup (95%), e held. The catalogue: K 12.5 m/s, 0.07582708 M Jup, e 0.345.

![TOI-1272 b folded, TESS](figures/TOI-1272_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1272 b subtracted; 68,536 points over 1683.38 d, white noise 1795 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.16861 d | 1755 | 1.05 | 7.658 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 30.77907 d | 1755 | 1.05 | 7.658 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 26.38206 d | 1754 | 1.05 | 7.657 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 36.93488 d | 1754 | 1.05 | 7.656 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 61.55794 d | 1709 | 1.14 | 7.591 | 3 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

