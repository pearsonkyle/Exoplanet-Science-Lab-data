# TOI-150

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271893367 | 44 | 30 min, 2 min | 597,247 | 2458325 to 2461046 |

## TOI-150.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 177 | 177 | 1.79 | 0.07582 +0.00019 −0.00021 | 89.70 +0.22 −0.35 | 0.043 +0.050 −0.031 | 8.29 +0.02 −0.03 | 5.818 +0.015 −0.012 | 5749 +29 −31 | ok, not converged, 59 windows |

TESS fit: 59 of 177 windows fitted (one in 3), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 177 times over 7.4 yr; T0 2459655.914559 ± 0.000108, P 5.85742154 ± 7.2e-7 d; χ²ᵣ 1.28, scatter 2.31 min (median error 1.79 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3.555 ± 65.9 ms/yr (ΔBIC 5.172).

![O − C of TOI-150.01](figures/TOI-150.01_oc.svg)

**Transits and velocities in one fit** (3 velocities: CORALIE14 CORALIE · DRS 3.3.12, 3; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 272.4 m/s, mass < 2.625 M Jup (95%), e held. The catalogue: K 240 m/s, 2.51 M Jup, e 0.262.

![TOI-150.01 folded, TESS](figures/TOI-150.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-150.01 subtracted; 594,645 points over 2720.49 d, white noise 1577 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.857491 d | 99.91 | 6.95 | 10.35 | 177 | residue (inconsistent depths: χ²/dof 4.8) |
| 41.00243 d | 204.6 | 7.39 | 9.161 | 30 | alias |
| 11.71469 d | 126.2 | 6.1 | 8.756 | 91 | residue (inconsistent depths: χ²/dof 3.5) |
| 93.72012 d | 338 | 7.01 | 8.567 | 10 | candidate (inconsistent depths: χ²/dof 4.6) |
| 23.42982 d | 143.5 | 7.17 | 8.01 | 48 | residue (inconsistent depths: χ²/dof 3.4) |

![Periodogram, TESS](figures/residual_tess.svg)

