# Kepler-1981

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003634051 | 18 | 29 min | 65,268 | 2454954 to 2456424 |

## Kepler-1981 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 7.27 | 0.02703 +0.00037 −0.00044 | 89.96 +0.03 −0.04 | 0.131 +0.147 −0.093 | 210.33 +3.60 −5.79 | 16.717 +0.198 −0.206 | 730 +20 −23 | ok, 3 windows |

**All missions on one line:** 3 times over 2.5 yr; T0 2455646.603484 ± 0.002950, P 453.54214085 ± 3.4e-3 d; χ²ᵣ 0.3718, scatter 2.77 min (median error 7.27 min). No flag.

![O − C of Kepler-1981 b](figures/Kepler-1981_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1981 b folded, Kepler](figures/Kepler-1981_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1981 b subtracted; 65,022 points over 1470.42 d, white noise 146.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.11273 d | 49.1 | 3.17 | 6.195 | 68 | candidate |
| 79.26658 d | 74.49 | 5.33 | 6.055 | 16 | candidate (one transit deviates (epoch 2, 4.9σ; another planet's transit or a gap's edge?)) |
| 73.1768 d | 67.11 | 5.54 | 5.881 | 19 | candidate |
| 92.29925 d | 52.5 | 11.7 | 5.843 | 14 | candidate (inconsistent depths: χ²/dof 6.1) |
| 58.79253 d | 40.7 | 12.3 | 5.759 | 23 | alias (inconsistent depths: χ²/dof 4.9; odd/even depths differ by 3.0σ (65 and 22 ppm): an eclipsing binary at 117.5851 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

