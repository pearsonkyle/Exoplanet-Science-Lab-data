# Kepler-290

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007102227 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-290 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 94 | folded (SNR 25.7) | — | 0.02660 +0.00074 −0.00072 | 88.80 +0.11 −0.11 | 0.692 +0.035 −0.039 | 33.17 +1.40 −1.27 | 2.555 +0.060 −0.077 | 708 +40 −38 | ok, 83 windows |

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455689.81387 ± 0.00209, P 14.5892430 ± 0.0000723 d, 640 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-290 b folded, Kepler](figures/Kepler-290_b_kepler_fold.svg)

## Kepler-290 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 37 | 31 | 12.6 | 0.03402 +0.00091 −0.00090 | 89.69 +0.16 −0.11 | 0.336 +0.102 −0.162 | 61.75 +2.18 −2.48 | 4.451 +0.096 −0.098 | 1157 +63 −60 | ok, 31 windows |

**All missions on one line:** 31 times over 3.8 yr; T0 2455622.388634 ± 0.001770, P 36.77064358 ± 1.8e-4 d; χ²ᵣ 1.347, scatter 15.23 min (median error 12.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): 43720 ± 33100 ms/yr (ΔBIC 1.088).

![O − C of Kepler-290 c](figures/Kepler-290_c_oc.svg)

**Velocities:** no velocities.

![Kepler-290 c folded, Kepler](figures/Kepler-290_c_kepler_fold.svg)

## Kepler-290 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1734 | folded (SNR 12.3) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 1868 transits folded at one period: T0 2455694.09135 ± 0.000855, P 0.7640182 ± 0.00000155 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-290 b, Kepler-290 c, Kepler-290 d subtracted; 64,615 points over 1459.45 d, white noise 478.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.0722 d | 182.5 | 2.38 | 6.24 | 66 | candidate |
| 22.82156 d | 153.3 | 3.24 | 5.741 | 59 | candidate (inconsistent depths: χ²/dof 1.9) |
| 4.645068 d | 84.29 | 1.79 | 5.136 | 281 | candidate (one transit deviates (epoch 41, 5.0σ; another planet's transit or a gap's edge?)) |
| 0.5277124 d | 65.52 | 0.302 | 4.851 | 0 |  (0 transits with data) |
| 0.5719519 d | 60.11 | 0.365 | 4.779 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

