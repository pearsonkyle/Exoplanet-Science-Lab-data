# TOI-1824

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 142387023 | 8 | 30 min, 2 min | 114,199 | 2458711 to 2460395 |

## TOI-1824 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 3.24 | 0.03054 +0.00051 −0.00049 | 89.41 +0.13 −0.12 | 0.414 +0.067 −0.079 | 39.92 +1.33 −1.34 | 4.116 +0.043 −0.043 | 932 +31 −30 | ok, 8 windows |

**All missions on one line:** 8 times over 4.6 yr; T0 2459540.993487 ± 0.000664, P 22.80850574 ± 2.7e-5 d; χ²ᵣ 0.81, scatter 2.417 min (median error 3.24 min). No flag.

Period change (not significant): -3930 ± 3680 ms/yr (ΔBIC 0.9381).

![O − C of TOI-1824 b](figures/TOI-1824_b_oc.svg)

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 225.5 m/s, mass < 2.876 M Jup (95%), e held. The catalogue: K 3.93 m/s, 0.05034163 M Jup, e 0.

![TOI-1824 b folded, TESS](figures/TOI-1824_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1824 b subtracted; 113,691 points over 1683.33 d, white noise 606 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.73128 d | 504.3 | 4.49 | 8.512 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 97.19296 d | 436.1 | 4.49 | 8.262 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 81.59481 d | 384.6 | 4.75 | 7.702 | 3 | alias (single event: one transit carries 70% of the SNR²) |
| 54.39654 d | 379.6 | 4.75 | 7.564 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 70.90447 d | 478.5 | 3.78 | 7.435 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

