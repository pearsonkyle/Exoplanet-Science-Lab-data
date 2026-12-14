# Kepler-1318

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005871985 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1318 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 7 | 7.52 | 0.04079 +0.00094 −0.00103 | 89.88 +0.03 −0.03 | 0.427 +0.085 −0.109 | 199.50 +8.40 −8.27 | 7.746 +0.145 −0.117 | 1664 +78 −83 | ok, 7 windows |

**All missions on one line:** 7 times over 3.5 yr; T0 2455740.919323 ± 0.006000, P 213.26108892 ± 2.9e-3 d; χ²ᵣ 8.835, scatter 15.52 min (median error 7.52 min). Flags: excess scatter.

![O − C of Kepler-1318 b](figures/Kepler-1318_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1318 b folded, Kepler](figures/Kepler-1318_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1318 b subtracted; 64,582 points over 1459.45 d, white noise 391.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.85568 d | 327.6 | 3.99 | 7.812 | 14 | threshold (one transit deviates (epoch 4, 3.3σ; another planet's transit or a gap's edge?)) |
| 92.74999 d | 506 | 2.32 | 7.66 | 10 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 9, 10.8σ; another planet's transit or a gap's edge?)) |
| 46.37402 d | 360.6 | 1.84 | 7.436 | 24 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 18, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ (235 and 539 ppm): an eclipsing binary at 92.7480 d?) |
| 85.61203 d | 352.8 | 2.45 | 7.114 | 17 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 10, 11.3σ; another planet's transit or a gap's edge?)) |
| 68.5984 d | 342.3 | 2.46 | 6.994 | 17 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 12, 10.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

