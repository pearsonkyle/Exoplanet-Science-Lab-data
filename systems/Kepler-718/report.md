# Kepler-718

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268924036 | 7 | 2 min | 129,724 | 2459420 to 2460559 |
| Kepler | kplr007849854 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-718 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 88 | folded (SNR 24.4) | — | 0.17187 +0.00512 −0.00481 | 84.32 +0.95 −0.86 | 0.657 +0.058 −0.073 | 6.63 +0.44 −0.41 | 2.318 +0.085 −0.078 | 29539 +1788 −1632 | ok, 88 windows |
| Kepler | 653 | 653 | 0.974 | 0.11675 +0.00054 −0.00110 | 83.98 +0.35 −0.15 | 0.675 +0.011 −0.025 | 6.44 +0.14 −0.05 | 2.185 +0.004 −0.009 | 13630 +126 −256 | ok, not converged, 653 windows |

TESS: too shallow to time transit by transit; all 94 transits folded at one period: T0 2459990.10219 ± 0.00165, P 2.0523451 ± 0.0000103 d, 27200 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 653 times over 4.0 yr; T0 2455680.166090 ± 0.000028, P 2.05234988 ± 1.4e-7 d; χ²ᵣ 1.133, scatter 1.137 min (median error 0.974 min). No flag.

No period stands out in the O − C.

Period change (not significant): 25.38 ± 23.2 ms/yr (ΔBIC 5.128).

![O − C of Kepler-718 b](figures/Kepler-718_b_oc.svg)

**Velocities:** no velocities.

![Kepler-718 b folded, TESS](figures/Kepler-718_b_tess_fold.svg)

![Kepler-718 b folded, Kepler](figures/Kepler-718_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-718 b subtracted; 129,257 points over 1139.22 d, white noise 70800 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.8815 d | 44280 | 1.98 | 6.177 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 57.25433 d | 44280 | 1.98 | 6.177 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 77.29367 d | 48280 | 1.98 | 6.057 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 81.04333 d | 38910 | 2.78 | 5.982 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 20.01101 d | 30530 | 0.686 | 5.476 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-718 b subtracted; 64,673 points over 1459.45 d, white noise 496.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.00662 d | 332.4 | 3.06 | 6.192 | 18 | candidate (one transit deviates (epoch 17, 5.3σ; another planet's transit or a gap's edge?)) |
| 6.168535 d | 134.4 | 1.48 | 6.092 | 207 | candidate |
| 2.370051 d | 89.33 | 0.894 | 5.123 | 0 |  (0 transits with data) |
| 1.665549 d | 125.2 | 0.301 | 4.991 | 0 |  (0 transits with data) |
| 1.637635 d | 76.25 | 0.721 | 4.728 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

