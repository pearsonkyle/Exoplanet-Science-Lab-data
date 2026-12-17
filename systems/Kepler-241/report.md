# Kepler-241

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137899939 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005794379 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-241 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | folded (SNR 45.8) | — | 0.03153 +0.00330 −0.00233 | 88.45 +0.88 −1.00 | 0.661 +0.161 −0.304 | 24.36 +5.80 −5.87 | 3.171 +0.142 −0.084 | 994 +219 −142 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455695.13266 ± 0.00254, P 12.7181300 ± 0.0000768 d, 917 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-241 b folded, Kepler](figures/Kepler-241_b_kepler_fold.svg)

## Kepler-241 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | 37 | 9.94 | 0.03656 +0.00218 −0.00109 | 89.63 +0.26 −0.39 | 0.390 +0.270 −0.262 | 60.67 +4.51 −10.84 | 4.365 +0.105 −0.084 | 1337 +164 −78 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 37 times over 3.9 yr; T0 2455716.836379 ± 0.001090, P 36.06593435 ± 8.7e-5 d; χ²ᵣ 0.9258, scatter 10.76 min (median error 9.94 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6596 ± 15100 ms/yr (ΔBIC 3.419).

![O − C of Kepler-241 c](figures/Kepler-241_c_oc.svg)

**Velocities:** no velocities.

![Kepler-241 c folded, Kepler](figures/Kepler-241_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-241 b, Kepler-241 c subtracted; 36,396 points over 52.6537 d, white noise 33480 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.329251 d | 9104 | 0.493 | 5.738 | 37 | candidate |
| 0.7103768 d | 5506 | 0.62 | 5.462 | 73 | candidate |
| 3.554055 d | 12460 | 0.53 | 5.175 | 15 | candidate |
| 11.98108 d | 13500 | 1.31 | 5.12 | 5 | alias |
| 2.131081 d | 8591 | 0.647 | 4.994 | 24 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-241 b, Kepler-241 c subtracted; 64,591 points over 1459.45 d, white noise 441.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.97602 d | 163.4 | 1.46 | 5.794 | 103 | alias |
| 8.879941 d | 106.7 | 2.08 | 5.4 | 152 | candidate |
| 5.085145 d | 109.5 | 1.1 | 5.311 | 60 | alias |
| 4.616454 d | 102.3 | 1.14 | 5.306 | 96 | candidate |
| 11.32758 d | 160.3 | 1.13 | 5.26 | 31 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

