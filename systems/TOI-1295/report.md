# TOI-1295

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219852584 | 41 | 30 min, 2 min | 507,155 | 2458683 to 2460663 |

## TOI-1295 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 292 | 276 | 1.19 | — | — | — | — | — | — | no posterior, 69 windows |

TESS fit: 69 of 276 windows fitted (one in 4), to keep the fit under 60000 points.

TESS fit: The sampler stopped (time limit reached) with 1.6 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 276 times over 5.4 yr; T0 2459817.473326 ± 0.000055, P 3.19688355 ± 3.0e-7 d; χ²ᵣ 1.13, scatter 1.527 min (median error 1.19 min). No flag.

No period stands out in the O − C.

Period change (not significant): -38.71 ± 34.4 ms/yr (ΔBIC 4.187).

![O − C of TOI-1295 b](figures/TOI-1295_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1295 b subtracted; 504,655 points over 1979.4 d, white noise 1483 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.196937 d | 75.26 | 8.74 | 10.34 | 293 | residue (inconsistent depths: χ²/dof 4.1) |
| 1.59846 d | 49.55 | 8.69 | 9.632 | 584 | residue (inconsistent depths: χ²/dof 2.8; odd/even depths differ by 5.4σ; odd/even depths differ by 5.3σ (78 and 23 ppm): an eclipsing binary at 3.1969 d?) |
| 6.393855 d | 92.96 | 8.57 | 9.122 | 152 | residue (inconsistent depths: χ²/dof 3.4) |
| 22.37883 d | 159.7 | 8.5 | 8.27 | 40 | candidate (inconsistent depths: χ²/dof 2.9) |
| 12.78779 d | 117.6 | 8.65 | 7.998 | 71 | residue (inconsistent depths: χ²/dof 4.2) |

![Periodogram, TESS](figures/residual_tess.svg)

