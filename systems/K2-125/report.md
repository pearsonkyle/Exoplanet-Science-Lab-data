# K2-125

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212398486 | 1 | 29 min | 3,425 | 2457217 to 2457296 |

## K2-125 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 4 | 4 | 4.24 | 0.05156 +0.00175 −0.00165 | 89.77 +0.14 −0.15 | 0.262 +0.160 −0.167 | 65.59 +2.68 −2.89 | 2.562 +0.090 −0.089 | 2658 +183 −167 | ok, 4 windows |

**All missions on one line:** 4 times over 0.2 yr; T0 2457243.084453 ± 0.001680, P 21.75199287 ± 1.7e-3 d; χ²ᵣ 1.219, scatter 3.232 min (median error 4.24 min). No flag.

![O − C of K2-125 b](figures/K2-125_b_oc.svg)

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the amplitude is not measured: K < 15630 m/s, mass < 155.9 M Jup (95%), e held.

![K2-125 b folded, K2](figures/K2-125_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-125 b subtracted; 3,352 points over 78.826 d, white noise 477.9 ppm; periods 0.5 to 39.413 d; the periodogram's noise floor is SNR 3.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.844471 d | 546.2 | 3.05 | 8.61 | 16 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (246 and 845 ppm): an eclipsing binary at 9.6889 d?) |
| 35.89853 d | 2262 | 1.25 | 8.191 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 1.573468 d | 5762 | 0.112 | 7.926 | 0 | alias (0 transits with data) |
| 0.6743687 d | 14160 | 0.125 | 7.861 | 0 | alias (0 transits with data) |
| 1.185145 d | 48020 | 0.226 | 7.688 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

