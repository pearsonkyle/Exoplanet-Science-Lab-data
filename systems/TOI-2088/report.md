# TOI-2088

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441765914 | 41 | 2 min | 630,802 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 41 sectors; 5-95 % range 1.685 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 14.52 mmag (an upper bound).

## TOI-2088 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 5.53 | 0.03992 +0.00073 −0.00081 | 89.87 +0.07 −0.05 | 0.296 +0.100 −0.145 | 129.82 +3.82 −4.40 | 7.317 +0.077 −0.073 | 1594 +59 −64 | ok, 9 windows |

**All missions on one line:** 9 times over 5.1 yr; T0 2459642.717986 ± 0.001480, P 124.73004222 ± 2.7e-4 d; χ²ᵣ 1.217, scatter 7.69 min (median error 5.53 min). No flag.

Period change (not significant): 20760 ± 34600 ms/yr (ΔBIC 1.759).

![O − C of TOI-2088 b](figures/TOI-2088_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 544.2 m/s, mass < 12.66 M Jup (95%), e held.

![TOI-2088 b folded, TESS](figures/TOI-2088_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2088 b subtracted; 627,959 points over 1979.44 d, white noise 1586 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.64703 d | 525.3 | 1.62 | 5.881 | 9 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 22, 4.3σ; another planet's transit or a gap's edge?)) |
| 94.08905 d | 498.7 | 1.54 | 5.802 | 10 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 20, 4.3σ; another planet's transit or a gap's edge?)) |
| 89.47871 d | 392.8 | 3.03 | 5.603 | 9 | candidate |
| 78.98656 d | 332.3 | 3.13 | 5.164 | 10 | alias (single event: one transit carries 56% of the SNR²) |
| 69.60349 d | 408.5 | 1.39 | 5.085 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

