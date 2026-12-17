# Kepler-427

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158668572 | 1 | 2 min | 13,317 | 2460480 to 2460506 |
| Kepler | kplr007950644 | 22 | 29 min, 59 s | 479,399 | 2454965 to 2456424 |

## Kepler-427 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.48) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | 116 | 0.606 | 0.09071 +0.00033 −0.00033 | 89.07 +0.11 −0.09 | 0.308 +0.027 −0.033 | 19.07 +0.18 −0.16 | 4.316 +0.006 −0.005 | 8229 +60 −60 | ok, not converged, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.48; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 116 times over 4.0 yr; T0 2455680.100627 ± 0.000039, P 10.29099444 ± 9.9e-7 d; χ²ᵣ 1.059, scatter 0.8962 min (median error 0.606 min). No flag.

No period stands out in the O − C.

Period change (not significant): -268.5 ± 169 ms/yr (ΔBIC 2.076).

![O − C of Kepler-427 b](figures/Kepler-427_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-427 b folded, Kepler](figures/Kepler-427_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-427 b subtracted; 13,218 points over 26.4087 d, white noise 17610 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 2.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.538009 d | 10420 | 2 | 5.018 | 3 | unstable (single event: one transit carries 69% of the SNR²) |
| 1.000902 d | 6333 | 0.575 | 4.816 | 19 | candidate |
| 5.509717 d | 10270 | 0.934 | 4.585 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 2.223966 d | 6600 | 0.985 | 4.545 | 9 | candidate |
| 6.994519 d | 11180 | 2.15 | 4.522 | 3 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-427 b subtracted; 478,236 points over 1459.45 d, white noise 201.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.37123 d | 37.23 | 2.84 | 6.859 | 287 | alias |
| 86.00357 d | 158.8 | 2.74 | 6.814 | 16 | candidate (one transit deviates (epoch 7, -2.9σ; another planet's transit or a gap's edge?)) |
| 2.185493 d | 24.22 | 3.18 | 6.69 | 576 | alias |
| 3.650648 d | 24.19 | 4.92 | 6.452 | 346 | alias |
| 0.6860622 d | 27.58 | 0.69 | 6.269 | 429 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

