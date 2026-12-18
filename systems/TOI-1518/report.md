# TOI-1518

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 427761355 | 7 | 30 min, 2 min | 86,782 | 2458765 to 2460636 |

## TOI-1518 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | 83 | 0.494 | 0.10015 +0.00047 −0.00062 | 77.97 +0.13 −0.15 | 0.866 +0.004 −0.004 | 4.16 +0.03 −0.03 | 2.437 +0.007 −0.007 | 10031 +94 −124 | ok, not converged, 83 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 83 times over 5.1 yr; T0 2460248.255204 ± 0.000041, P 1.90261204 ± 2.1e-7 d; χ²ᵣ 0.6757, scatter 0.5973 min (median error 0.494 min). No flag.

No period stands out in the O − C.

Period change (not significant): 20.59 ± 23.6 ms/yr (ΔBIC 3.659).

![O − C of TOI-1518 b](figures/TOI-1518_b_oc.svg)

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 635.5 m/s, mass < 6.041 M Jup (95%), e held. The catalogue: K 192 m/s, 1.83 M Jup, e 0.01.

![TOI-1518 b folded, TESS](figures/TOI-1518_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1518 b subtracted; 86,370 points over 1871.28 d, white noise 514 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.902615 d | 261.6 | 1.78 | 18.25 | 86 | residue (secondary eclipse at phase 0.435, 41% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 0.951305 d | 145.2 | 2.02 | 14.77 | 171 | residue (odd/even depths differ by 10.1σ; odd/even depths differ by 10.3σ (45 and 246 ppm): an eclipsing binary at 1.9026 d?) |
| 0.6342037 d | 104.4 | 2.2 | 13.07 | 251 | residue |
| 3.805224 d | 247.8 | 2.08 | 12.99 | 45 | residue (secondary eclipse at phase 0.498, 90% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |
| 5.707838 d | 299.4 | 1.79 | 12.37 | 30 | residue (secondary eclipse at phase 0.333, 79% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

