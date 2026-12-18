# NGTS-13

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 454069765 | 7 | 30 min, 10 min, 2 min | 74,811 | 2458572 to 2461125 |

## NGTS-13 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 37 | 4.68 | 0.06464 +0.00061 −0.00054 | 89.17 +0.59 −0.88 | 0.103 +0.105 −0.073 | 6.76 +0.06 −0.11 | 5.175 +0.029 −0.031 | 4179 +79 −70 | ok, not converged, 37 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 37 times over 7.0 yr; T0 2460154.551765 ± 0.000510, P 4.11907910 ± 2.4e-6 d; χ²ᵣ 0.953, scatter 4.919 min (median error 4.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): -71.19 ± 222 ms/yr (ΔBIC 3.509).

![O − C of NGTS-13 b](figures/NGTS-13_b_oc.svg)

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 1162 m/s, mass < 10.55 M Jup (95%), e held. The catalogue: K 526.1 m/s, 4.84 M Jup, e 0.086.

![NGTS-13 b folded, TESS](figures/NGTS-13_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-13 b subtracted; 74,485 points over 2553.53 d, white noise 3205 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.97048 d | 4437 | 2.6 | 11.7 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (2510 and 5606 ppm): an eclipsing binary at 189.9410 d?) |
| 62.22204 d | 4436 | 2.6 | 11.7 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 11, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (2510 and 5605 ppm): an eclipsing binary at 124.4441 d?) |
| 75.18496 d | 4432 | 2.6 | 11.68 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 9, -3.2σ; another planet's transit or a gap's edge?)) |
| 79.04306 d | 3921 | 3.34 | 11.49 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 8, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.7σ (5578 and 2133 ppm): an eclipsing binary at 158.0861 d?) |
| 90.89951 d | 3922 | 3.34 | 11.49 | 2 | untested (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, -3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

