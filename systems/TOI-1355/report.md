# TOI-1355

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 372264750 | 9 | 30 min, 2 min | 83,227 | 2458739 to 2460610 |

## TOI-1355 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 91 | 91 | 0.958 | — | — | — | — | — | — | no posterior, 91 windows |

TESS fit: The sampler stopped (time limit reached) with 1.5 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 91 times over 5.1 yr; T0 2460127.031964 ± 0.000080, P 2.17026279 ± 4.1e-7 d; χ²ᵣ 1.05, scatter 2.102 min (median error 0.958 min). No flag.

No period stands out in the O − C.

Period change (not significant): 19.13 ± 39.5 ms/yr (ΔBIC 4.265).

![O − C of TOI-1355 b](figures/TOI-1355_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1355 b subtracted; 82,811 points over 1871.62 d, white noise 357.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.170259 d | 248.6 | 2.08 | 20.62 | 91 | residue (secondary eclipse at phase 0.700, 48% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 4.340526 d | 244.1 | 2.07 | 14.64 | 49 | residue (secondary eclipse at phase 0.500, 100% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |
| 0.7234272 d | 92.18 | 2.73 | 14.23 | 276 | residue (inconsistent depths: χ²/dof 1.5) |
| 1.085128 d | 112.1 | 2.06 | 13.03 | 182 | residue (inconsistent depths: χ²/dof 2.1; odd/even depths differ by 16.0σ; odd/even depths differ by 15.5σ (-17 and 250 ppm): an eclipsing binary at 2.1703 d?) |
| 0.5425642 d | 77.39 | 2.18 | 12.95 | 365 | residue (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 4.8σ; odd/even depths differ by 5.1σ (48 and 108 ppm): an eclipsing binary at 1.0851 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

