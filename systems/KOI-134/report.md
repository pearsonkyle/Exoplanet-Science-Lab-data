# KOI-134

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271772050 | 10 | 30 min, 10 min, 2 min | 90,377 | 2458683 to 2460559 |
| Kepler | kplr009032900 | 24 | 29 min, 59 s | 594,249 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.275 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## KOI-134 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 20 | 1.33 | 0.06614 +0.00028 −0.00035 | 89.51 +0.10 −0.07 | 0.323 +0.040 −0.061 | 41.91 +0.78 −0.62 | 11.519 +0.028 −0.026 | 4374 +37 −46 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

Kepler fit: Short cadence binned to 300 s in 7 windows (the model integrates over the longer exposure).

**All missions on one line:** 20 times over 3.9 yr; T0 2455593.100284 ± 0.105000, P 67.53293742 ± 1.8e-2 d; χ²ᵣ 250900, scatter 687.8 min (median error 1.33 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1511.4 d, half-amplitude 1630 ± 4.25 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.01e-9 (near the sampling: an alias is possible).

![O − C of KOI-134 b](figures/KOI-134_b_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 4634 m/s, mass < 120.3 M Jup (95%), e held.

![KOI-134 b folded, Kepler](figures/KOI-134_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-134 b subtracted; 89,950 points over 1875.84 d, white noise 5765 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.24204 d | 4408 | 7.21 | 8.302 | 2 | residue (single event: one transit carries 55% of the SNR²) |
| 90.79445 d | 3433 | 7.88 | 8.243 | 3 | alias |
| 60.52963 d | 3433 | 7.88 | 8.243 | 3 | unstable |
| 86.79661 d | 4070 | 7.89 | 7.632 | 2 | unstable (single event: one transit carries 59% of the SNR²) |
| 79.52451 d | 4993 | 3.65 | 7.389 | 3 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-134 b subtracted; 592,701 points over 1459.45 d, white noise 156.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.30927 d | 84.54 | 4.54 | 5.944 | 27 | alias |
| 1.882511 d | 34.24 | 0.837 | 5.831 | 200 | alias |
| 18.00253 d | 63.86 | 2.79 | 5.799 | 64 | candidate |
| 1.540112 d | 22.34 | 1.71 | 5.792 | 764 | alias |
| 23.2961 d | 78.1 | 2.09 | 5.614 | 50 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-134 b subtracted; 678,332 points over 5594.69 d, white noise 167.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.30754 d | 100.5 | 3.24 | 6.408 | 33 | alias |
| 80.61492 d | 131.4 | 3.44 | 6.319 | 18 | alias |
| 68.91371 d | 89.91 | 7.11 | 6.279 | 20 | residue (single event: one transit carries 52% of the SNR²) |
| 55.36398 d | 94.18 | 4.4 | 5.932 | 25 | unstable |
| 59.47693 d | 99.92 | 3.69 | 5.911 | 25 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

