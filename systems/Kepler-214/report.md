# Kepler-214

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164785720 | 10 | 2 min | 169,104 | 2459391 to 2460559 |
| Kepler | kplr008738735 | 17 | 29 min, 59 s | 225,335 | 2454965 to 2456424 |

## Kepler-214 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | 60 | 17.7 | 0.01848 +0.00030 −0.00028 | 89.02 +0.56 −0.45 | 0.288 +0.114 −0.161 | 16.86 +0.55 −0.70 | 6.932 +0.080 −0.075 | 342 +11 −10 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 60 times over 3.9 yr; T0 2455684.073788 ± 0.001580, P 15.66064672 ± 5.4e-5 d; χ²ᵣ 1.013, scatter 24.64 min (median error 17.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3685 ± 9860 ms/yr (ΔBIC 3.953).

![O − C of Kepler-214 b](figures/Kepler-214_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-214 b folded, Kepler](figures/Kepler-214_b_kepler_fold.svg)

## Kepler-214 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 22.6) | — | 0.01344 +0.00036 −0.00033 | 88.86 +0.22 −0.19 | 0.502 +0.061 −0.079 | 25.13 +1.17 −0.96 | 7.685 +0.121 −0.103 | 181 +10 −9 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455688.23672 ± 0.00677, P 28.7796982 ± 0.000463 d, 169 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-214 c folded, Kepler](figures/Kepler-214_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-214 b, Kepler-214 c subtracted; 168,417 points over 1168.55 d, white noise 8979 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.71475 d | 2631 | 8.48 | 6.823 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 88.96737 d | 2782 | 7.21 | 6.823 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 59.31158 d | 2782 | 7.21 | 6.823 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 90.77496 d | 2594 | 7.14 | 6.584 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 60.51664 d | 2594 | 7.14 | 6.584 | 4 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-214 b, Kepler-214 c subtracted; 224,756 points over 1459.45 d, white noise 166.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.30645 d | 121.1 | 1.4 | 6.198 | 30 | candidate |
| 10.08472 d | 52.24 | 1.51 | 5.128 | 110 | candidate |
| 7.31161 d | 54.43 | 0.979 | 5.125 | 15 | candidate |
| 3.275602 d | 28.34 | 1.64 | 5.069 | 343 | alias |
| 6.22091 d | 38.46 | 1.58 | 4.906 | 179 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

