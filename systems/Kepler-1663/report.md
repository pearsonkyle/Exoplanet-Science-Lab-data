# Kepler-1663

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 407001589 | 9 | 10 min, 3 min, 2 min | 84,433 | 2459391 to 2460559 |
| Kepler | kplr011187837 | 37 | 29 min, 59 s | 1,375,465 | 2454965 to 2456391 |

## Kepler-1663 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 71 | 69 | 5.48 | 0.04388 +0.00058 −0.00055 | 89.63 +0.22 −0.17 | 0.252 +0.106 −0.146 | 38.50 +1.00 −1.23 | 3.533 +0.040 −0.034 | 1925 +51 −48 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 53 windows (the model integrates over the longer exposure).

**All missions on one line:** 69 times over 3.9 yr; T0 2455760.496292 ± 0.000455, P 17.60462257 ± 2.0e-5 d; χ²ᵣ 0.8883, scatter 5.623 min (median error 5.48 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6536 ± 3290 ms/yr (ΔBIC 0.2985).

![O − C of Kepler-1663 b](figures/Kepler-1663_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1663 b folded, Kepler](figures/Kepler-1663_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1663 b subtracted; 84,005 points over 1168.56 d, white noise 21230 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.76075 d | 42040 | 1.25 | 7.286 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 62.50716 d | 42040 | 1.25 | 7.286 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 72.15295 d | 43440 | 0.948 | 6.574 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 6.988233 d | 7159 | 1.1 | 6.242 | 32 | alias |
| 15.82868 d | 12300 | 0.996 | 6.163 | 14 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1663 b subtracted; 1,371,943 points over 1426.42 d, white noise 2527 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.40493 d | 748.3 | 0.908 | 8.022 | 17 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 10.9; odd/even depths differ by 3.6σ) |
| 58.45128 d | 747.2 | 1.11 | 8.02 | 17 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.7; odd/even depths differ by 4.9σ; odd/even depths differ by 5.3σ (215 and 1213 ppm): an eclipsing binary at 116.9026 d?) |
| 39.45254 d | 469.8 | 1.35 | 6.986 | 28 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 22, 10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (219 and 746 ppm): an eclipsing binary at 78.9051 d?) |
| 8.320304 d | 213.1 | 1.16 | 6.46 | 128 | candidate (one transit deviates (epoch 75, 9.1σ; another planet's transit or a gap's edge?)) |
| 5.75432 d | 243.8 | 0.602 | 6.317 | 161 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

