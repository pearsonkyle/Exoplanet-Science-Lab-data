# TOI-198

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 12421862 | 5 | 2 min | 75,198 | 2458354 to 2461291 |

## TOI-198 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 8 | 3.87 | 0.03130 +0.00082 −0.00085 | 89.74 +0.18 −0.28 | 0.122 +0.123 −0.083 | 31.17 +0.55 −0.70 | 2.195 +0.032 −0.030 | 980 +52 −53 | ok, 8 windows |

**All missions on one line:** 8 times over 8.0 yr; T0 2460052.095316 ± 0.002080, P 10.21522357 ± 1.7e-5 d; χ²ᵣ 5.566, scatter 8.434 min (median error 3.87 min). Flags: excess scatter.

Period change (not significant): -797.4 ± 1700 ms/yr (ΔBIC 0.8498).

![O − C of TOI-198 b](figures/TOI-198_b_oc.svg)

**Transits and velocities in one fit** (10 velocities: HARPS pre-2015, 10; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 15.35 m/s, mass < 0.08401 M Jup (95%), e held. The catalogue: K 1.673 m/s, 0.00997394 M Jup, e 0.15.

![TOI-198 b folded, TESS](figures/TOI-198_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-198 b subtracted; 74,622 points over 2936.62 d, white noise 1004 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.14995 d | 572.7 | 3.86 | 7.634 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 42.80711 d | 572.5 | 3.86 | 7.633 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 48.59185 d | 572.5 | 3.86 | 7.633 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 56.18338 d | 465.2 | 3.27 | 7.057 | 3 | alias |
| 38.25316 d | 491.5 | 3.86 | 7.045 | 3 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

