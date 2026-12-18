# TOI-1259 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 288735205 | 32 | 2 min | 495,096 | 2458683 to 2460663 |

## TOI-1259 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 203 | 201 | 0.421 | 0.14941 +0.00065 −0.00062 | 89.24 +0.29 −0.20 | 0.162 +0.042 −0.061 | 12.20 +0.08 −0.08 | 2.483 +0.005 −0.005 | 22324 +193 −185 | ok, not converged, 101 windows |

TESS fit: 101 of 201 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 201 times over 5.4 yr; T0 2459698.792424 ± 0.000023, P 3.47797916 ± 1.4e-7 d; χ²ᵣ 1.262, scatter 0.5384 min (median error 0.421 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4.287 ± 15.7 ms/yr (ΔBIC 5.21).

![O − C of TOI-1259 A b](figures/TOI-1259_A_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 878.2 m/s, mass < 5.353 M Jup (95%), e held. The catalogue: K 72 m/s, 0.44363561 M Jup, e 0.

![TOI-1259 A b folded, TESS](figures/TOI-1259_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1259 A b subtracted; 492,924 points over 1979.44 d, white noise 1855 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.70148 d | 526.3 | 4.25 | 9.416 | 12 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 14, 8.1σ; another planet's transit or a gap's edge?)) |
| 24.34533 d | 386.4 | 3.26 | 9.265 | 31 | candidate (inconsistent depths: χ²/dof 3.1) |
| 99.10609 d | 696 | 3.6 | 8.032 | 6 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 9, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.8σ (1000 and 341 ppm): an eclipsing binary at 198.2122 d?) |
| 58.7596 d | 511 | 3.28 | 7.81 | 12 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 11.1; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (293 and 703 ppm): an eclipsing binary at 117.5192 d?) |
| 55.63289 d | 668.7 | 2.08 | 7.443 | 11 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 17, 7.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

