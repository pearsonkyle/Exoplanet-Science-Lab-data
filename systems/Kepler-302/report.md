# Kepler-302

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007898352 | 22 | 29 min, 59 s | 422,765 | 2454965 to 2456424 |

## Kepler-302 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 39 | folded (SNR 29.5) | — | 0.02767 +0.00066 −0.00066 | 89.45 +0.29 −0.21 | 0.371 +0.111 −0.186 | 38.25 +1.98 −2.04 | 5.790 +0.088 −0.097 | 766 +37 −36 | ok, 39 windows |

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455704.05505 ± 0.00502, P 30.1836051 ± 0.00036 d, 753 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-302 b folded, Kepler](figures/Kepler-302_b_kepler_fold.svg)

## Kepler-302 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 10 | 2.52 | 0.09376 +0.00086 −0.00088 | 89.50 +0.02 −0.02 | 0.834 +0.011 −0.014 | 96.42 +2.61 −2.22 | 7.142 +0.074 −0.072 | 8792 +162 −164 | ok, 10 windows |

**All missions on one line:** 10 times over 3.8 yr; T0 2455760.585051 ± 0.000754, P 127.28236239 ± 2.1e-4 d; χ²ᵣ 1.769, scatter 3.312 min (median error 2.52 min). No flag.

No period stands out in the O − C.

Period change (not significant): 59230 ± 34500 ms/yr (ΔBIC -2.904).

![O − C of Kepler-302 c](figures/Kepler-302_c_oc.svg)

**Velocities:** no velocities.

![Kepler-302 c folded, Kepler](figures/Kepler-302_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-302 b, Kepler-302 c subtracted; 421,708 points over 1459.45 d, white noise 494.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.28391 d | 466.9 | 1.95 | 6.89 | 17 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 13, 16.2σ; another planet's transit or a gap's edge?)) |
| 68.00705 d | 244.5 | 6 | 6.747 | 18 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 14, 6.9σ; another planet's transit or a gap's edge?)) |
| 83.3005 d | 425.7 | 2.37 | 6.743 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 15.7σ; another planet's transit or a gap's edge?)) |
| 56.79457 d | 505 | 1.22 | 6.399 | 11 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 20.0) |
| 51.45472 d | 272.6 | 2.73 | 5.896 | 25 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 15.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

