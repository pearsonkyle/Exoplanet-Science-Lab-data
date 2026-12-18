# TOI-1437

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198356533 | 42 | 2 min | 660,047 | 2458683 to 2460663 |

## TOI-1437 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | 40 | 11.9 | 0.01859 +0.00028 −0.00027 | 88.98 +0.19 −0.18 | 0.511 +0.064 −0.075 | 24.48 +1.06 −1.07 | 6.141 +0.062 −0.053 | 346 +11 −10 | ok, not converged, 40 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 40 times over 5.4 yr; T0 2459812.346836 ± 0.001470, P 18.84086145 ± 4.3e-5 d; χ²ᵣ 1.531, scatter 15.38 min (median error 11.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3618 ± 5150 ms/yr (ΔBIC 2.933).

![O − C of TOI-1437 b](figures/TOI-1437_b_oc.svg)

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 271.9 m/s, mass < 3.832 M Jup (95%), e held. The catalogue: K 2.24 m/s, 0.03020498 M Jup, e 0.17.

![TOI-1437 b folded, TESS](figures/TOI-1437_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1437 b subtracted; 657,020 points over 1979.43 d, white noise 530.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.87923 d | 136.4 | 2.18 | 5.524 | 11 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 2, 5.9σ; another planet's transit or a gap's edge?)) |
| 88.99788 d | 159.2 | 1.04 | 4.962 | 13 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 2, 6.1σ; another planet's transit or a gap's edge?)) |
| 73.3495 d | 70.69 | 5.56 | 4.564 | 10 | alias |
| 45.65821 d | 69.57 | 2.66 | 4.376 | 21 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 39, 5.6σ; another planet's transit or a gap's edge?)) |
| 67.58174 d | 91.12 | 2.28 | 4.303 | 15 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 2, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (21 and 165 ppm): an eclipsing binary at 135.1635 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

