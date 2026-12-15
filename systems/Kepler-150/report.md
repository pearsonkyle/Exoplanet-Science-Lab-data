# Kepler-150

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005351250 | 29 | 29 min, 59 s | 936,086 | 2454965 to 2456424 |

## Kepler-150 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 325 | folded (SNR 15.1) | — | 0.01313 +0.00093 −0.00094 | 88.27 +1.13 −1.26 | 0.320 +0.223 −0.209 | 10.55 +0.46 −0.37 | 2.353 +0.154 −0.214 | 172 +25 −24 | ok, 93 windows |

Kepler: too shallow to time transit by transit; all 350 transits folded at one period: T0 2455695.54686 ± 0.00226, P 3.4280417 ± 0.0000184 d, 162 ppm in the fold.

Kepler fit: 93 of 278 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-150 b folded, Kepler](figures/Kepler-150_b_kepler_fold.svg)

## Kepler-150 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 149 | 141 | 6.38 | 0.03423 +0.00050 −0.00041 | 89.08 +0.49 −0.38 | 0.287 +0.103 −0.148 | 17.79 +0.60 −0.63 | 3.144 +0.027 −0.022 | 1172 +35 −28 | ok, 141 windows |

Kepler fit: Short cadence binned to 300 s in 79 windows (the model integrates over the longer exposure).

**All missions on one line:** 141 times over 4.0 yr; T0 2455707.361154 ± 0.000373, P 7.38198703 ± 7.1e-6 d; χ²ᵣ 1.237, scatter 7.798 min (median error 6.38 min). No flag.

No period stands out in the O − C.

Period change (not significant): -363.9 ± 1090 ms/yr (ΔBIC 4.81).

![O − C of Kepler-150 c](figures/Kepler-150_c_oc.svg)

**Velocities:** no velocities.

![Kepler-150 c folded, Kepler](figures/Kepler-150_c_kepler_fold.svg)

## Kepler-150 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 87 | folded (SNR 37.7) | — | 0.02607 +0.00045 −0.00046 | 89.52 +0.31 −0.31 | 0.215 +0.125 −0.136 | 25.42 +0.57 −0.90 | 3.784 +0.035 −0.034 | 680 +24 −24 | ok, 87 windows |

Kepler: too shallow to time transit by transit; all 99 transits folded at one period: T0 2455690.64952 ± 0.00327, P 12.5609481 ± 0.0000974 d, 685 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-150 d folded, Kepler](figures/Kepler-150_d_kepler_fold.svg)

## Kepler-150 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 36 | folded (SNR 22.7) | — | 0.02287 +0.00062 −0.00066 | 89.50 +0.18 −0.14 | 0.404 +0.093 −0.135 | 46.36 +2.14 −2.05 | 4.773 +0.101 −0.100 | 523 +29 −30 | ok, 36 windows |

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455695.02312 ± 0.00437, P 30.8256881 ± 0.00032 d, 524 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-150 e folded, Kepler](figures/Kepler-150_e_kepler_fold.svg)

## Kepler-150 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 28 | 0.03626 +0.00131 −0.00121 | 89.96 +0.03 −0.03 | 0.248 +0.161 −0.170 | 343.23 +13.93 −15.73 | 14.046 +0.752 −0.487 | 1315 +97 −86 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Velocities:** no velocities.

![Kepler-150 f folded, Kepler](figures/Kepler-150_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-150 b, Kepler-150 c, Kepler-150 d, Kepler-150 e, Kepler-150 f subtracted; 933,632 points over 1459.45 d, white noise 1565 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.53475 d | 225 | 9.62 | 9.038 | 15 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 15.7) |
| 93.80423 d | 482.8 | 3.09 | 8.817 | 11 | threshold |
| 90.76561 d | 270.8 | 7.78 | 8.772 | 12 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 9, 10.5σ; another planet's transit or a gap's edge?)) |
| 61.16262 d | 192.1 | 8.05 | 8.331 | 20 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 14.1; odd/even depths differ by 5.0σ; odd/even depths differ by 5.2σ (72 and 312 ppm): an eclipsing binary at 122.3252 d?) |
| 44.94988 d | 242.9 | 4.84 | 8.301 | 24 | threshold (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 19, 9.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

