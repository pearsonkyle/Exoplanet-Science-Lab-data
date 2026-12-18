# Qatar-3

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 291751373 | 3 | 30 min, 2 min | 35,835 | 2458765 to 2460610 |

## Qatar-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | 20 | 3.05 | 0.08816 +0.00124 −0.00134 | 86.79 +2.01 −1.73 | 0.352 +0.148 −0.213 | 6.25 +0.33 −0.46 | 3.180 +0.049 −0.046 | 7772 +220 −235 | ok, 20 windows |

**All missions on one line:** 20 times over 2.1 yr; T0 2460221.650370 ± 0.000570, P 2.50791056 ± 3.9e-6 d; χ²ᵣ 1.601, scatter 3.837 min (median error 3.05 min). No flag.

No period stands out in the O − C.

Period change (not significant): 38600 ± 15000 ms/yr (ΔBIC -7.652).

![O − C of Qatar-3 b](figures/Qatar-3_b_oc.svg)

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 23950 m/s, mass < 192.2 M Jup (95%), e held. The catalogue: K 587 m/s, 4.31 M Jup, e 0.

**Long baseline:** 26 times over 7.841 yr (literature 6, TESS 20): dP/dt 218.2 ± 106 ms/yr (ΔBIC -0.9945). No flag; Q′★ above 1.6e+25 (95%) if the planet raises the tide.

![All published times of Qatar-3 b](figures/Qatar-3_b_baseline.svg)

![Qatar-3 b folded, TESS](figures/Qatar-3_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-3 b subtracted; 35,655 points over 1845.6 d, white noise 4944 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 6.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.92549 d | 3303 | 7.7 | 8.406 | 2 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.3σ (2998 and 22238 ppm): an eclipsing binary at 73.8510 d?) |
| 43.08107 d | 2852 | 10.1 | 8.347 | 2 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?)) |
| 41.12284 d | 2852 | 10.1 | 8.347 | 2 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?)) |
| 2.235136 d | 716.5 | 5.26 | 6.583 | 35 | residue (inconsistent depths: χ²/dof 4.7) |
| 13.34669 d | 1532 | 7.58 | 6.573 | 5 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 136, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (787 and 2966 ppm): an eclipsing binary at 26.6934 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

