# TOI-1994

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 445903569 | 8 | 30 min, 2 min | 106,715 | 2458544 to 2461074 |

## TOI-1994 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | 46 | 2.11 | 0.05562 +0.00043 −0.00049 | 84.45 +1.71 −1.12 | 0.398 +0.066 −0.110 | 5.84 +0.24 −0.18 | 3.912 +0.020 −0.022 | 3094 +48 −54 | ok, not converged, 46 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 46 times over 6.9 yr; T0 2460080.622699 ± 0.000222, P 4.03371509 ± 1.2e-6 d; χ²ᵣ 0.9962, scatter 2.415 min (median error 2.11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 78.51 ± 101 ms/yr (ΔBIC 3.221).

![O − C of TOI-1994 b](figures/TOI-1994_b_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the amplitude is not measured: K < 4052 m/s, mass < 43.43 M Jup (95%), e 0.412 +0.117 −0.153, ω 150.8 +18.7 −51.7°. The catalogue: K 1970 m/s, 22.1 M Jup, e 0.341.

![TOI-1994 b folded, TESS](figures/TOI-1994_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1994 b subtracted; 106,289 points over 2529.62 d, white noise 1266 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.033735 d | 113.2 | 11.7 | 8.106 | 49 | residue (one transit deviates (epoch 626, -5.8σ; another planet's transit or a gap's edge?)) |
| 61.17888 d | 332.9 | 10.8 | 7.527 | 5 | candidate |
| 56.47406 d | 300.9 | 12.7 | 7.425 | 5 | candidate |
| 30.58944 d | 261.1 | 10.8 | 6.996 | 7 | alias (odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (86 and 333 ppm): an eclipsing binary at 61.1789 d?) |
| 44.73872 d | 620.1 | 3.05 | 6.974 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

