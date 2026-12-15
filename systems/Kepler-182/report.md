# Kepler-182

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267672183 | 3 | 2 min | 46,137 | 2460480 to 2460559 |
| Kepler | kplr012058931 | 17 | 29 min, 59 s | 98,728 | 2454965 to 2456424 |

## Kepler-182 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 30.8) | — | 0.01855 +0.00038 −0.00044 | 88.72 +0.71 −0.59 | 0.323 +0.127 −0.175 | 14.47 +0.59 −0.75 | 5.015 +0.065 −0.058 | 344 +14 −16 | ok, 130 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455691.53550 ± 0.0042, P 9.8258644 ± 0.0000979 d, 340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-182 b folded, Kepler](figures/Kepler-182_b_kepler_fold.svg)

## Kepler-182 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.5) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 52 | 14.4 | 0.02718 +0.00046 −0.00051 | 89.22 +0.45 −0.34 | 0.326 +0.121 −0.183 | 23.88 +0.97 −1.22 | 6.451 +0.084 −0.079 | 739 +25 −27 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 52 times over 3.9 yr; T0 2455603.032553 ± 0.001440, P 20.68417703 ± 7.4e-5 d; χ²ᵣ 1.121, scatter 16.75 min (median error 14.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4961 ± 12600 ms/yr (ΔBIC 3.778).

![O − C of Kepler-182 c](figures/Kepler-182_c_oc.svg)

**Velocities:** no velocities.

![Kepler-182 c folded, Kepler](figures/Kepler-182_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-182 b, Kepler-182 c subtracted; 45,873 points over 79.3183 d, white noise 17880 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.526244 d | 4681 | 0.494 | 5.61 | 40 | candidate |
| 5.842318 d | 4600 | 1.54 | 5.155 | 11 | candidate |
| 5.9196 d | 3837 | 2.42 | 5.152 | 11 | candidate |
| 14.64635 d | 5040 | 2.67 | 5.094 | 5 | alias |
| 2.522709 d | 3762 | 0.914 | 4.908 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-182 b, Kepler-182 c subtracted; 98,372 points over 1459.46 d, white noise 343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.540997 d | 101.6 | 1.25 | 5.695 | 97 | alias |
| 78.23632 d | 215.8 | 3.11 | 5.693 | 17 | candidate |
| 2.524695 d | 88.84 | 0.581 | 5.398 | 10 | alias |
| 5.449537 d | 85.59 | 1.28 | 5.345 | 134 | candidate |
| 4.164471 d | 103 | 0.676 | 5.321 | 7 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

