# TOI-1232

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 364395234 | 36 | 30 min, 2 min | 486,164 | 2458325 to 2460988 |

## TOI-1232 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | 53 | 5.87 | 0.08836 +0.00122 −0.00207 | 88.60 +0.38 −0.25 | 0.484 +0.060 −0.113 | 21.13 +1.06 −0.88 | 4.725 +0.053 −0.054 | 7808 +217 −362 | ok, not converged, 53 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 53 times over 7.3 yr; T0 2459727.152339 ± 0.001810, P 14.25448955 ± 2.8e-5 d; χ²ᵣ 12.65, scatter 23.51 min (median error 5.87 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 237.53 d, half-amplitude 24.47 ± 1.46 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000236 (near the sampling: an alias is possible).

![O − C of TOI-1232 b](figures/TOI-1232_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 777.6 m/s, mass < 9.732 M Jup (95%), e held. The catalogue: K 56.1 m/s, 0.694 M Jup, e 0.065.

![TOI-1232 b folded, TESS](figures/TOI-1232_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1232 b subtracted; 484,110 points over 2662.9 d, white noise 2655 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Listed: 1.375751 d (7096 ppm, SNR 182.9, 590 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.375751 d | 7096 | 2.16 | 182.9 | 590 | threshold (secondary eclipse at phase 0.491, 610 ppm (SNR 15.9): the planet's dayside, or an eclipsing binary) |
| 0.6878769 d | 3801 | 2.2 | 139.4 | 1188 | alias (inconsistent depths: χ²/dof 12.3; odd/even depths differ by 117.2σ; odd/even depths differ by 117.5σ (7048 and 642 ppm): an eclipsing binary at 1.3758 d?) |
| 2.751512 d | 6922 | 2.29 | 126 | 292 | alias (secondary eclipse at phase 0.502, 97% of the transit's depth (SNR 122.0): a companion that bright is a star (eclipsing binary)) |
| 4.127267 d | 7102 | 2.14 | 107.8 | 203 | alias (secondary eclipse at phase 0.668, 101% of the transit's depth (SNR 107.1): a companion that bright is a star (eclipsing binary)) |
| 5.503022 d | 7088 | 2.18 | 91.88 | 147 | alias (secondary eclipse at phase 0.750, 100% of the transit's depth (SNR 91.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

