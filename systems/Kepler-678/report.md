# Kepler-678

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27533282 | 1 | 2 min | 36,034 | 2460368 to 2460584 |
| Kepler | kplr012020329 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-678 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| Kepler | 189 | 189 | 5.03 | 0.04928 +0.00107 −0.00041 | 88.18 +1.07 −1.63 | 0.242 +0.187 −0.140 | 7.66 +0.17 −0.51 | 7.437 +0.062 −0.033 | 2428 +107 −40 | ok, not converged, 189 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 189 times over 4.0 yr; T0 2455686.848294 ± 0.000322, P 7.27503735 ± 5.6e-6 d; χ²ᵣ 1.617, scatter 6.913 min (median error 5.03 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1038 ± 908 ms/yr (ΔBIC 3.13).

![O − C of Kepler-678 b](figures/Kepler-678_b_oc.svg)

**Velocities:** no velocities.

![Kepler-678 b folded, Kepler](figures/Kepler-678_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-678 b subtracted; 35,857 points over 216.64 d, white noise 44600 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.776343 d | 13180 | 0.547 | 5.778 | 18 | alias |
| 15.35565 d | 22390 | 0.859 | 5.626 | 3 | candidate |
| 0.7598484 d | 10870 | 0.207 | 5.604 | 65 | candidate |
| 7.678728 d | 15680 | 0.974 | 5.298 | 6 | alias |
| 6.247283 d | 9500 | 1.69 | 5.283 | 9 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-678 b subtracted; 64,579 points over 1459.45 d, white noise 373.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.64742 d | 271.8 | 4.52 | 6.843 | 14 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 11, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 6.525459 d | 150 | 0.788 | 5.862 | 0 |  (0 transits with data) |
| 65.50472 d | 134.7 | 7.4 | 5.828 | 22 | alias (inconsistent depths: χ²/dof 3.1) |
| 5.969965 d | 122.8 | 0.831 | 5.237 | 0 |  (0 transits with data) |
| 1.76541 d | 70.31 | 0.74 | 5.149 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

