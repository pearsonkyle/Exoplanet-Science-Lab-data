# Qatar-10

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229791084 | 42 | 30 min, 2 min | 510,615 | 2458683 to 2460663 |

## Qatar-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 552 | 549 | 1.25 | 0.12690 +0.00082 −0.00071 | 87.01 +0.77 −0.72 | 0.264 +0.058 −0.064 | 5.06 +0.07 −0.08 | 2.748 +0.010 −0.011 | 16104 +208 −181 | ok, not converged, 138 windows |

TESS fit: 138 of 549 windows fitted (one in 4), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 549 times over 5.4 yr; T0 2459824.130187 ± 0.000039, P 1.64532672 ± 1.1e-7 d; χ²ᵣ 1.025, scatter 1.444 min (median error 1.25 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8.818 ± 12.8 ms/yr (ΔBIC 5.82).

![O − C of Qatar-10 b](figures/Qatar-10_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1603 m/s, mass < 10.79 M Jup (95%), e held. The catalogue: K 114 m/s, 0.736 M Jup, e 0.

![Qatar-10 b folded, TESS](figures/Qatar-10_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-10 b subtracted; 508,282 points over 1979.4 d, white noise 3635 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.645325 d | 334.2 | 5.5 | 22.36 | 561 | residue (inconsistent depths: χ²/dof 3.4) |
| 3.29064 d | 366.1 | 5.39 | 16.9 | 274 | residue (inconsistent depths: χ²/dof 2.8; secondary eclipse at phase 0.489, 79% of the transit's depth (SNR 13.6): a companion that bright is a star (eclipsing binary)) |
| 0.8226667 d | 209 | 3.92 | 16.67 | 1116 | residue (inconsistent depths: χ²/dof 2.4; odd/even depths differ by 13.1σ; odd/even depths differ by 13.1σ (48 and 376 ppm): an eclipsing binary at 1.6453 d?) |
| 6.5813 d | 406.1 | 5.89 | 13.94 | 139 | residue (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.255, 80% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 4.935977 d | 352.4 | 5.36 | 13.37 | 186 | residue (inconsistent depths: χ²/dof 2.6; secondary eclipse at phase 0.325, 87% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

