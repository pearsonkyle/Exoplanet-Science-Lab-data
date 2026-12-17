# Kepler-471

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268604331 | 9 | 30 min, 2 min | 132,081 | 2458683 to 2460559 |
| Kepler | kplr007778437 | 18 | 29 min, 59 s | 341,854 | 2454965 to 2456424 |

## Kepler-471 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | folded (SNR 25.9) | — | 0.07551 +0.00180 −0.00187 | 87.56 +1.48 −1.22 | 0.350 +0.141 −0.206 | 8.21 +0.41 −0.52 | 4.765 +0.104 −0.093 | 5702 +276 −279 | ok, 47 windows |
| Kepler | 206 | 205 | 0.956 | 0.07631 +0.00021 −0.00024 | 87.13 +0.20 −0.18 | 0.412 +0.022 −0.024 | 8.24 +0.09 −0.08 | 4.642 +0.007 −0.008 | 5824 +32 −36 | ok, not converged, 205 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459619.38350 ± 0.0039, P 5.0142499 ± 0.0000361 d, 5400 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 42 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 205 times over 4.0 yr; T0 2455718.309473 ± 0.000052, P 5.01423483 ± 6.2e-7 d; χ²ᵣ 1.401, scatter 1.152 min (median error 0.956 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 18.44 ± 108 ms/yr (ΔBIC 5.282).

![O − C of Kepler-471 b](figures/Kepler-471_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 219 times over 15.31 yr (Kepler 205, TESS 14): dP/dt -10.89 ± 37.7 ms/yr (ΔBIC 5.306). No flag.

![All published times of Kepler-471 b](figures/Kepler-471_b_baseline.svg)

![Kepler-471 b folded, TESS](figures/Kepler-471_b_tess_fold.svg)

![Kepler-471 b folded, Kepler](figures/Kepler-471_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-471 b subtracted; 131,580 points over 1875.84 d, white noise 11230 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.45673 d | 3212 | 9.85 | 6.943 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 61.63782 d | 3212 | 9.85 | 6.943 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 46.22836 d | 3212 | 9.85 | 6.943 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 42.69336 d | 3619 | 4.59 | 6.532 | 6 | candidate |
| 36.9876 d | 2457 | 10.5 | 6.126 | 5 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 30, -3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-471 b subtracted; 340,780 points over 1459.45 d, white noise 197.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.5. Listed: 1.103248 d (28.83 ppm, SNR 7.397, 1011 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.014226 d | 182.8 | 0.511 | 7.633 | 42 | residue |
| 1.103248 d | 28.83 | 11.2 | 7.397 | 1011 | threshold |
| 1.065032 d | 25.23 | 12.6 | 6.979 | 1046 | alias |
| 0.9478779 d | 22.79 | 12.4 | 6.655 | 1175 | alias |
| 2.273784 d | 28.61 | 18.8 | 6.621 | 496 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

