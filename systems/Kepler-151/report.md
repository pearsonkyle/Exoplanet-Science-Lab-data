# Kepler-151

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137410997 | 4 | 2 min | 73,057 | 2460313 to 2460559 |
| Kepler | kplr005791986 | 20 | 29 min, 59 s | 274,626 | 2454965 to 2456424 |

## Kepler-151 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | 76 | 7.26 | 0.03446 +0.00054 −0.00061 | 88.56 +0.10 −0.10 | 0.763 +0.023 −0.027 | 30.34 +1.22 −1.14 | 2.680 +0.044 −0.044 | 1187 +37 −42 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 76 times over 3.9 yr; T0 2455694.863263 ± 0.000582, P 15.22893516 ± 2.3e-5 d; χ²ᵣ 1.133, scatter 7.969 min (median error 7.26 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1053 ± 3670 ms/yr (ΔBIC 4.238).

![O − C of Kepler-151 b](figures/Kepler-151_b_oc.svg)

**Velocities:** no velocities.

![Kepler-151 b folded, Kepler](figures/Kepler-151_b_kepler_fold.svg)

## Kepler-151 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 29.3) | — | 0.02462 +0.00055 −0.00054 | 89.01 +0.08 −0.08 | 0.720 +0.033 −0.035 | 41.82 +1.74 −1.64 | 3.291 +0.061 −0.078 | 606 +28 −26 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 56 transits folded at one period: T0 2455695.33425 ± 0.00268, P 24.6745721 ± 0.000157 d, 533 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-151 c folded, Kepler](figures/Kepler-151_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-151 b, Kepler-151 c subtracted; 72,684 points over 246.34 d, white noise 21420 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.475759 d | 11010 | 0.475 | 6.3 | 14 | candidate |
| 13.32255 d | 9235 | 1.36 | 6.257 | 7 | candidate |
| 12.05615 d | 10720 | 0.754 | 6.123 | 9 | candidate (single event: one transit carries 60% of the SNR²) |
| 9.041101 d | 7754 | 0.998 | 5.65 | 11 | candidate |
| 13.52689 d | 5581 | 2.72 | 5.312 | 7 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-151 b, Kepler-151 c subtracted; 273,839 points over 1459.45 d, white noise 282.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.30937 d | 150.2 | 1.67 | 6.516 | 59 | candidate |
| 33.92975 d | 142.4 | 3.02 | 6.466 | 35 | alias |
| 1.272987 d | 38.71 | 1.47 | 6.393 | 943 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.7453551 d | 47.3 | 0.522 | 6.072 | 202 | alias (inconsistent depths: χ²/dof 1.9) |
| 7.816015 d | 76.7 | 2.03 | 5.976 | 161 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

