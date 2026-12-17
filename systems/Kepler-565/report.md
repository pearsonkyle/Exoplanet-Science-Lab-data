# Kepler-565

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010123064 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-565 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 320 | 303 | 7.67 | 0.03462 +0.00035 −0.00032 | 89.15 +0.57 −0.79 | 0.147 +0.128 −0.098 | 9.85 +0.13 −0.27 | 3.372 +0.027 −0.027 | 1199 +24 −22 | ok, not converged, 303 windows |

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 303 times over 4.0 yr; T0 2455677.075113 ± 0.000313, P 4.24374692 ± 3.2e-6 d; χ²ᵣ 1.114, scatter 9.251 min (median error 7.67 min). No flag.

No period stands out in the O − C.

Period change (not significant): 260 ± 553 ms/yr (ΔBIC 5.467).

![O − C of Kepler-565 b](figures/Kepler-565_b_oc.svg)

**Velocities:** no velocities.

![Kepler-565 b folded, Kepler](figures/Kepler-565_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-565 b subtracted; 64,581 points over 1459.45 d, white noise 353.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.37132 d | 288.8 | 3.05 | 7.772 | 19 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 13, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (451 and 113 ppm): an eclipsing binary at 140.7426 d?) |
| 75.92784 d | 263.5 | 4.01 | 7.549 | 16 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 12, 12.4σ; another planet's transit or a gap's edge?)) |
| 71.20343 d | 214.6 | 5.22 | 7.319 | 18 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 13, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (330 and 76 ppm): an eclipsing binary at 142.4069 d?) |
| 96.75595 d | 379.8 | 2.35 | 7.195 | 13 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 9, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (549 and 233 ppm): an eclipsing binary at 193.5119 d?) |
| 68.08695 d | 268.3 | 2.79 | 7.102 | 21 | threshold (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 14, 12.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

