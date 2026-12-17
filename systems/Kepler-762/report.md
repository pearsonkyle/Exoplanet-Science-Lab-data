# Kepler-762

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159725995 | 8 | 2 min | 136,726 | 2459391 to 2460559 |
| Kepler | kplr010272640 | 22 | 29 min, 59 s | 568,051 | 2455185 to 2456424 |

## Kepler-762 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | folded (SNR 17.7) | — | 0.10734 +0.00349 −0.00373 | 87.45 +1.59 −1.30 | 0.343 +0.150 −0.208 | 7.70 +0.39 −0.46 | 3.953 +0.101 −0.109 | 11521 +762 −786 | ok, 52 windows |
| Kepler | 287 | 287 | 1.5 | 0.10384 +0.00044 −0.00048 | 88.02 +0.45 −0.29 | 0.280 +0.038 −0.060 | 8.11 +0.12 −0.09 | 3.805 +0.009 −0.012 | 10782 +92 −100 | ok, not converged, 287 windows |

TESS: too shallow to time transit by transit; all 60 transits folded at one period: T0 2459974.94959 ± 0.00314, P 3.7705686 ± 0.0000351 d, 11000 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 98 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 287 times over 3.4 yr; T0 2455902.752704 ± 0.000121, P 3.77055247 ± 1.2e-6 d; χ²ᵣ 4.734, scatter 5.192 min (median error 1.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -79.91 ± 251 ms/yr (ΔBIC 5.178).

![O − C of Kepler-762 b](figures/Kepler-762_b_oc.svg)

**Velocities:** no velocities.

![Kepler-762 b folded, TESS](figures/Kepler-762_b_tess_fold.svg)

![Kepler-762 b folded, Kepler](figures/Kepler-762_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-762 b subtracted; 136,125 points over 1168.55 d, white noise 38120 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.05896 d | 11650 | 7.44 | 6.82 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 88.20989 d | 11010 | 7.44 | 6.559 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 67.54047 d | 12400 | 5.74 | 6.318 | 3 | alias (single event: one transit carries 61% of the SNR²) |
| 60.02885 d | 9316 | 8.13 | 6.268 | 4 | alias |
| 56.55266 d | 13420 | 2.5 | 6.056 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-762 b subtracted; 566,646 points over 1238.55 d, white noise 530.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.56. Listed: 2.020984 d (273.8 ppm, SNR 16.07, 541 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.020984 d | 273.8 | 18.4 | 16.07 | 541 | threshold (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (377 and 175 ppm): an eclipsing binary at 4.0420 d?) |
| 4.041246 d | 341.7 | 23.2 | 15.86 | 271 | residue (inconsistent depths: χ²/dof 1.5) |
| 8.083249 d | 407.8 | 17.5 | 11.69 | 136 | alias (one transit deviates (epoch 25, -4.2σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.497, 91% of the transit's depth (SNR 10.5): a companion that bright is a star (eclipsing binary)) |
| 2.044066 d | 180.5 | 18.5 | 10.55 | 534 | threshold (inconsistent depths: χ²/dof 1.8) |
| 28.28045 d | 530.6 | 24.5 | 9.458 | 38 | threshold (one transit deviates (epoch 43, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (758 and 339 ppm): an eclipsing binary at 56.5609 d?; secondary eclipse at phase 0.862, 82% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

