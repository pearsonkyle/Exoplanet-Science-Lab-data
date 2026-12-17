# Kepler-763

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63130782 | 1 | 2 min | 18,137 | 2460533 to 2460559 |
| Kepler | kplr010141900 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-763 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 0.83) | — | — | — | — | — | — | — | not run |
| Kepler | 1109 | folded (SNR 15.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1196 transits folded at one period: T0 2455694.22977 ± 0.00103, P 1.1965525 ± 0.00000293 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-763 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 12.1 | 0.24192 +0.00933 −0.01006 | 89.60 +0.28 −0.42 | 0.073 +0.077 −0.050 | 10.47 +0.47 −0.36 | 3.719 +0.143 −0.176 | 58523 +4600 −4767 | ok, 6 windows |
| Kepler | 329 | folded (SNR 13.8) | — | 0.01561 +0.00095 −0.00089 | 88.26 +1.10 −0.78 | 0.378 +0.158 −0.235 | 12.51 +0.55 −0.55 | 2.340 +0.151 −0.169 | 244 +30 −27 | ok, 140 windows |

Kepler: too shallow to time transit by transit; all 352 transits folded at one period: T0 2455695.30505 ± 0.00185, P 4.0966836 ± 0.000018 d, 229 ppm in the fold.

**All missions on one line:** 6 times over 0.1 yr; T0 2460545.695229 ± 0.056700, P 4.10470129 ± 3.3e-2 d; χ²ᵣ 262.3, scatter 157.8 min (median error 12.1 min). Flags: excess scatter.

![O − C of Kepler-763 c](figures/Kepler-763_c_oc.svg)

**Velocities:** no velocities.

![Kepler-763 c folded, TESS](figures/Kepler-763_c_tess_fold.svg)

![Kepler-763 c folded, Kepler](figures/Kepler-763_c_kepler_fold.svg)

## Kepler-763 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 11.1 | 0.24944 +0.00944 −0.01000 | 89.63 +0.25 −0.41 | 0.100 +0.111 −0.069 | 15.54 +0.65 −0.63 | 4.056 +0.180 −0.174 | 62220 +4797 −4890 | ok, 4 windows |
| Kepler | 201 | folded (SNR 15.1) | — | 0.01761 +0.00092 −0.00096 | 88.21 +0.63 −0.40 | 0.531 +0.103 −0.174 | 17.08 +0.79 −0.79 | 2.535 +0.185 −0.178 | 310 +33 −33 | ok, 186 windows |

Kepler: too shallow to time transit by transit; all 223 transits folded at one period: T0 2455696.63221 ± 0.00189, P 6.5033356 ± 0.0000292 d, 320 ppm in the fold.

**All missions on one line:** 4 times over 0.1 yr; T0 2460541.489483 ± 0.058900, P 6.49130097 ± 4.9e-2 d; χ²ᵣ 239.6, scatter 121.4 min (median error 11.1 min). No flag.

![O − C of Kepler-763 d](figures/Kepler-763_d_oc.svg)

**Velocities:** no velocities.

![Kepler-763 d folded, TESS](figures/Kepler-763_d_tess_fold.svg)

![Kepler-763 d folded, Kepler](figures/Kepler-763_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-763 b, Kepler-763 c, Kepler-763 d subtracted; 18,059 points over 25.8066 d, white noise 35210 ppm; periods 0.5 to 12.903 d; the periodogram's noise floor is SNR 0.976. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6977371 d | 33470 | 3.65 | 6.635 | 37 | alias |
| 1.046008 d | 37290 | 3.37 | 5.837 | 25 | alias |
| 1.394572 d | 37320 | 3.39 | 5.095 | 19 | alias |
| 2.093474 d | 37420 | 3.87 | 4.585 | 13 | alias |
| 1.745 d | 38090 | 3.36 | 4.381 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-763 b, Kepler-763 c, Kepler-763 d subtracted; 64,631 points over 1459.45 d, white noise 553.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.65512 d | 220.1 | 2.58 | 9.5 | 138 | threshold |
| 19.31044 d | 244.3 | 2.54 | 7.436 | 70 | alias |
| 4.827619 d | 134.1 | 1.54 | 6.301 | 266 | alias (odd/even depths differ by 5.9σ; odd/even depths differ by 5.8σ (259 and 14 ppm): an eclipsing binary at 9.6552 d?) |
| 1.046186 d | 49.56 | 2.41 | 6.267 | 1281 | candidate |
| 2.092345 d | 56 | 2.85 | 5.459 | 646 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

