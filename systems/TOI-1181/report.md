# TOI-1181

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229510866 | 41 | 30 min, 2 min | 517,404 | 2458683 to 2460663 |

## TOI-1181 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 431 | 424 | 0.939 | — | — | — | — | — | — | no posterior, 85 windows |

TESS fit: 85 of 424 windows fitted (one in 5), to keep the fit under 60000 points.

TESS fit: The sampler stopped (time limit reached) with 3.5 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 424 times over 5.4 yr; T0 2459885.329847 ± 0.000034, P 2.10319397 ± 1.3e-7 d; χ²ᵣ 1.018, scatter 1.348 min (median error 0.939 min). No flag.

No period stands out in the O − C.

Period change (not significant): 12.69 ± 15 ms/yr (ΔBIC 5.317).

![O − C of TOI-1181 b](figures/TOI-1181_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1181 b subtracted; 514,842 points over 1979.4 d, white noise 1037 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.051624 d | 87.71 | 4.72 | 18.04 | 875 | residue (inconsistent depths: χ²/dof 2.1) |
| 2.103178 d | 89.38 | 6.35 | 14.36 | 445 | residue (inconsistent depths: χ²/dof 3.4; secondary eclipse at phase 0.524, 67% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 3.15486 d | 105.4 | 4.95 | 12.65 | 288 | residue (inconsistent depths: χ²/dof 1.6; secondary eclipse at phase 0.338, 80% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 4.206486 d | 105.3 | 5.51 | 11.32 | 217 | residue (inconsistent depths: χ²/dof 2.6; secondary eclipse at phase 0.501, 78% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 6.309617 d | 117.2 | 6.32 | 10.64 | 141 | residue (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.660, 71% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

