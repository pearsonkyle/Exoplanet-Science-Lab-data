# TOI-1296

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219854185 | 40 | 30 min, 2 min | 500,982 | 2458683 to 2460663 |

## TOI-1296 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 223 | 219 | 1.53 | 0.07579 +0.00042 −0.00031 | 88.37 +0.89 −0.73 | 0.188 +0.080 −0.102 | 6.59 +0.09 −0.12 | 4.865 +0.014 −0.014 | 5745 +63 −47 | ok, not converged, 73 windows |

TESS fit: 73 of 219 windows fitted (one in 3), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 219 times over 5.4 yr; T0 2459849.794283 ± 0.000076, P 3.94437297 ± 4.9e-7 d; χ²ᵣ 1.016, scatter 1.764 min (median error 1.53 min). No flag.

No period stands out in the O − C.

Period change (not significant): -12.22 ± 58 ms/yr (ΔBIC 5.344).

![O − C of TOI-1296 b](figures/TOI-1296_b_oc.svg)

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 384.2 m/s, mass < 3.242 M Jup (95%), e held. The catalogue: K 35 m/s, 0.29984733 M Jup, e 0.

![TOI-1296 b folded, TESS](figures/TOI-1296_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1296 b subtracted; 498,520 points over 1979.4 d, white noise 1509 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.94442 d | 108.7 | 6.75 | 12.13 | 227 | residue (inconsistent depths: χ²/dof 2.8) |
| 7.888791 d | 116.7 | 6.93 | 9.221 | 114 | residue (inconsistent depths: χ²/dof 2.3) |
| 1.972192 d | 58.32 | 6.5 | 9.066 | 450 | residue (inconsistent depths: χ²/dof 2.1; odd/even depths differ by 7.7σ; odd/even depths differ by 7.5σ (110 and 14 ppm): an eclipsing binary at 3.9444 d?) |
| 19.72197 d | 146.5 | 8.07 | 7.735 | 44 | alias (inconsistent depths: χ²/dof 2.9) |
| 15.77749 d | 128.9 | 7.39 | 7.593 | 59 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

