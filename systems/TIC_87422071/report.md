# TIC 87422071

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 87422071 | 4 | 30 min, 3 min, 2 min | 44,378 | 2458654 to 2461205 |

## TIC 87422071 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 8.08 | 0.06897 +0.00129 −0.00123 | 86.83 +0.27 −0.25 | 0.727 +0.029 −0.036 | 14.53 +0.60 −0.54 | 4.270 +0.074 −0.070 | 4756 +179 −168 | ok, 10 windows |

**All missions on one line:** 10 times over 7.0 yr; T0 2460692.255286 ± 0.001370, P 11.36492478 ± 2.1e-5 d; χ²ᵣ 1.398, scatter 6.293 min (median error 8.08 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4509 ± 1920 ms/yr (ΔBIC -5.447).

![O − C of TIC 87422071 b](figures/TIC_87422071_b_oc.svg)

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 2657 m/s, mass < 34 M Jup (95%), e held. The catalogue: K 101.63 m/s, 1.29 M Jup, e 0.124.

![TIC 87422071 b folded, TESS](figures/TIC_87422071_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 87422071 b subtracted; 44,068 points over 2550.58 d, white noise 2513 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 9.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.88634 d | 11500 | 3.52 | 22.1 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -8.1σ; another planet's transit or a gap's edge?)) |
| 31.92093 d | 11490 | 3.52 | 22.1 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -8.1σ; another planet's transit or a gap's edge?)) |
| 38.64113 d | 11490 | 3.52 | 22.1 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -8.1σ; another planet's transit or a gap's edge?)) |
| 52.44153 d | 11480 | 3.52 | 22.08 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -8.2σ; another planet's transit or a gap's edge?)) |
| 34.96102 d | 11480 | 3.52 | 22.08 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -8.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

