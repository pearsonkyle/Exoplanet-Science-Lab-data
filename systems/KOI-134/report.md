# KOI-134

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271772050 | 10 | 30 min, 10 min, 2 min | 90,377 | 2458683 to 2460559 |
| Kepler | kplr009032900 | 24 | 29 min, 59 s | 594,249 | 2454965 to 2456424 |

## KOI-134 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 20 | 1.33 | 0.06525 +0.00016 −0.00015 | 89.91 +0.06 −0.08 | 0.061 +0.058 −0.039 | 44.03 +0.12 −0.19 | 11.467 +0.021 −0.019 | 4257 +21 −19 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

Kepler fit: Short cadence binned to 300 s in 7 windows (the model integrates over the longer exposure).

**All missions on one line:** 20 times over 3.9 yr; T0 2455593.100284 ± 0.105000, P 67.53293742 ± 1.8e-2 d; χ²ᵣ 250900, scatter 687.8 min (median error 1.33 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1511.4 d, half-amplitude 1630 ± 4.25 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.01e-9 (near the sampling: an alias is possible).

![O − C of KOI-134 b](figures/KOI-134_b_oc.svg)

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

