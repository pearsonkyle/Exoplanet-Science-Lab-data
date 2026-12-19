# Kepler-463

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268481319 | 9 | 30 min, 10 min, 2 min | 85,110 | 2458683 to 2460559 |
| Kepler | kplr008711794 | 41 | 29 min, 59 s | 1,519,491 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 4.42 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 6.344 d in 1 of 11 seasons (not reliable), rms beyond its errors 1.597 mmag (an upper bound).

## Kepler-463 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | folded (SNR 7.64) | — | 0.04631 +0.02653 −0.01008 | 86.57 +0.23 −0.23 | 0.960 +0.044 −0.050 | 16.05 +0.57 −0.65 | 1.790 +0.360 −0.185 | 2144 +3161 −832 | ok, 24 windows |
| Kepler | 145 | 145 | 1.49 | 0.03411 +0.00028 −0.00037 | 87.19 +0.06 −0.05 | 0.889 +0.004 −0.004 | 18.15 +0.29 −0.23 | 2.001 +0.010 −0.011 | 1163 +19 −25 | ok, not converged, 73 windows |

TESS: too shallow to time transit by transit; all 31 transits folded at one period: T0 2459621.81439 ± 0.00249, P 8.9810373 ± 0.0000413 d, 1210 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler fit: 73 of 145 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 145 times over 4.0 yr; T0 2455652.206617 ± 0.000093, P 8.98101259 ± 2.3e-6 d; χ²ᵣ 1.203, scatter 2.136 min (median error 1.49 min). No flag.

No period stands out in the O − C.

Period change (not significant): -62.35 ± 425 ms/yr (ΔBIC 4.951).

![O − C of Kepler-463 b](figures/Kepler-463_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 1862 m/s, mass < 18.11 M Jup (95%), e held.

![Kepler-463 b folded, TESS](figures/Kepler-463_b_tess_fold.svg)

![Kepler-463 b folded, Kepler](figures/Kepler-463_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-463 b subtracted; 84,685 points over 1875.84 d, white noise 2723 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.20264 d | 77210 | 0.408 | 27.37 | 0 | alias (0 transits with data) |
| 92.74569 d | 73950 | 0.341 | 27.09 | 0 | threshold (0 transits with data) |
| 61.83046 d | 73950 | 0.341 | 27.09 | 0 | alias (0 transits with data) |
| 51.12004 d | 91850 | 0.442 | 27.06 | 0 | alias (0 transits with data) |
| 94.54036 d | 36520 | 0.259 | 19.51 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-463 b subtracted; 1,515,325 points over 1470.42 d, white noise 555.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.10218 d | 84.17 | 2.16 | 7.091 | 23 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 17, 7.2σ; another planet's transit or a gap's edge?)) |
| 77.95078 d | 75.3 | 3.41 | 6.965 | 17 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 12, 7.6σ; another planet's transit or a gap's edge?)) |
| 92.70657 d | 110 | 2.81 | 6.938 | 10 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 15.6) |
| 65.04799 d | 68.47 | 3.75 | 6.753 | 17 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 14, 6.3σ; another planet's transit or a gap's edge?)) |
| 3.33751 d | 27.95 | 0.819 | 5.709 | 309 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-463 b subtracted; 1,600,770 points over 5605.67 d, white noise 558.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.10315 d | 75.7 | 2.58 | 7.001 | 27 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 17, 7.7σ; another planet's transit or a gap's edge?)) |
| 63.06092 d | 101.6 | 1.7 | 6.821 | 23 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 15, 8.8σ; another planet's transit or a gap's edge?)) |
| 80.42283 d | 92.34 | 2.2 | 6.491 | 19 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 12, 8.7σ; another planet's transit or a gap's edge?)) |
| 72.65843 d | 69.11 | 3.05 | 5.982 | 20 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 13, 9.2σ; another planet's transit or a gap's edge?)) |
| 73.50712 d | 79.24 | 1.97 | 5.54 | 19 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

