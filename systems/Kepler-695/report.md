# Kepler-695

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171974763 | 3 | 2 min | 55,102 | 2459420 to 2459824 |
| Kepler | kplr005651104 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-695 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | folded (SNR 9.6) | — | 0.12448 +0.01739 −0.01066 | 85.68 +0.82 −0.83 | 0.770 +0.090 −0.114 | 10.23 +0.81 −0.71 | 1.865 +0.136 −0.120 | 15496 +4633 −2541 | ok, 26 windows |
| Kepler | 442 | 441 | 1.22 | 0.10660 +0.00075 −0.00081 | 85.35 +0.17 −0.15 | 0.778 +0.012 −0.014 | 9.60 +0.18 −0.16 | 1.912 +0.011 −0.010 | 11364 +161 −173 | ok, not converged, 441 windows |

TESS: too shallow to time transit by transit; all 28 transits folded at one period: T0 2459621.21517 ± 0.002, P 3.0403613 ± 0.000052 d, 12400 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 441 times over 4.0 yr; T0 2455702.225031 ± 0.000041, P 3.04033051 ± 2.9e-7 d; χ²ᵣ 1.048, scatter 1.292 min (median error 1.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): 113.4 ± 49.3 ms/yr (ΔBIC 0.5482).

![O − C of Kepler-695 b](figures/Kepler-695_b_oc.svg)

**Velocities:** no velocities.

![Kepler-695 b folded, TESS](figures/Kepler-695_b_tess_fold.svg)

![Kepler-695 b folded, Kepler](figures/Kepler-695_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-695 b subtracted; 54,946 points over 404.23 d, white noise 43250 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5516447 d | 6958 | 0.988 | 9.032 | 140 | threshold (secondary eclipse at phase 0.485, 81% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 0.6892849 d | 7034 | 0.993 | 8.02 | 108 | threshold |
| 0.8274382 d | 6340 | 1.34 | 7.887 | 92 | threshold |
| 1.103264 d | 5799 | 1.73 | 7.317 | 71 | alias |
| 1.379099 d | 9092 | 1.01 | 7.307 | 53 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-695 b subtracted; 64,666 points over 1459.45 d, white noise 448.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.19525 d | 403.2 | 2.77 | 6.746 | 13 | candidate |
| 31.42443 d | 225.3 | 2.43 | 6.44 | 43 | candidate |
| 2.750401 d | 133 | 0.497 | 5.713 | 0 |  (0 transits with data) |
| 2.439932 d | 88.75 | 0.752 | 4.978 | 0 |  (0 transits with data) |
| 2.659282 d | 71.82 | 1.16 | 4.805 | 179 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

