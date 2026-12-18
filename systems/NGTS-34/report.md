# NGTS-34

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 147277741 | 5 | 30 min, 10 min, 3 min | 24,630 | 2458544 to 2461074 |

## NGTS-34 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 5.54 | 0.02470 +0.00056 −0.00062 | 88.91 +0.07 −0.08 | 0.779 +0.024 −0.025 | 40.93 +1.53 −1.66 | 5.367 +0.121 −0.112 | 610 +28 −30 | ok, 5 windows |

**All missions on one line:** 5 times over 6.8 yr; T0 2460059.071827 ± 0.001980, P 43.12670676 ± 1.5e-4 d; χ²ᵣ 2.287, scatter 6.788 min (median error 5.54 min). No flag.

![O − C of NGTS-34 b](figures/NGTS-34_b_oc.svg)

**Transits and velocities in one fit** (7 velocities: HARPS15 · DRS 3.3.6, 7; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 4.823 m/s, mass < 0.1008 M Jup (95%), e held. The catalogue: K 2.97 m/s, 0.06009532 M Jup.

![NGTS-34 b folded, TESS](figures/NGTS-34_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-34 b subtracted; 24,425 points over 2529.26 d, white noise 283.6 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 12.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.76283 d | 1918 | 10.7 | 44.74 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -23.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.1σ; odd/even depths differ by 28.4σ (2747 and 119 ppm): an eclipsing binary at 121.5257 d?) |
| 64.55372 d | 1896 | 10.7 | 44.39 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, -24.1σ; another planet's transit or a gap's edge?)) |
| 57.21445 d | 1481 | 10.7 | 40.04 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.1σ; odd/even depths differ by 35.1σ (147 and 2745 ppm): an eclipsing binary at 114.4289 d?) |
| 63.34457 d | 1481 | 10.7 | 40.03 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -25.2σ; another planet's transit or a gap's edge?)) |
| 41.24762 d | 1480 | 10.7 | 40.01 | 2 | unstable (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, -25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.0σ; odd/even depths differ by 35.1σ (2745 and 147 ppm): an eclipsing binary at 82.4952 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

