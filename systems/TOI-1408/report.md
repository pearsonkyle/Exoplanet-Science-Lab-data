# TOI-1408

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 364186197 | 18 | 2 min | 281,291 | 2458739 to 2460663 |

## TOI-1408 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | 92 | 1.63 | — | — | — | — | — | — | no posterior, 92 windows |

TESS fit: The sampler stopped (time limit reached) with 7.9 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 92 times over 5.3 yr; T0 2459802.788257 ± 0.000396, P 4.42470808 ± 2.6e-6 d; χ²ᵣ 11.05, scatter 5.478 min (median error 1.63 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 138.6 d, half-amplitude 7.136 ± 0.245 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.98e-35.

![O − C of TOI-1408 b](figures/TOI-1408_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## TOI-1408 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 173 | part by part | — | 0.01423 +0.00042 −0.00043 | 83.44 +0.74 −0.70 | 0.609 +0.045 −0.055 | 5.32 +0.18 −0.17 | 2.573 +0.099 −0.060 | 202 +12 −12 | ok, not converged, 88 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458750.82663 ± null, P 2.1959104 ± 0.0000487 d, 51.6 ppm in the fold.

TESS fit: 88 of 176 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 397.7 m/s, mass < 3.024 M Jup (95%), e held.

![TOI-1408 c folded, TESS](figures/TOI-1408_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1408 b, TOI-1408 c subtracted; 280,025 points over 1924.13 d, white noise 569.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.381313 d | 71.98 | 2.18 | 9.759 | 169 | unstable |
| 99.79377 d | 386.8 | 2.69 | 7.705 | 3 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 5.0σ; another planet's transit or a gap's edge?)) |
| 76.74677 d | 213.6 | 3.18 | 7.586 | 8 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 11.8) |
| 98.03754 d | 378.9 | 3.37 | 6.699 | 4 | candidate (single event: one transit carries 85% of the SNR²) |
| 33.64339 d | 163.6 | 2.42 | 5.659 | 10 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 34, 7.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)
