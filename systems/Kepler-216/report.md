# Kepler-216

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270698499 | 4 | 2 min | 71,451 | 2460313 to 2460559 |
| Kepler | kplr009530945 | 20 | 29 min, 59 s | 274,625 | 2454965 to 2456424 |

## Kepler-216 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 164 | folded (SNR 45.8) | — | 0.01521 +0.00029 −0.00032 | 88.17 +0.89 −0.59 | 0.360 +0.095 −0.167 | 11.22 +0.50 −0.48 | 4.969 +0.117 −0.072 | 231 +9 −10 | ok, 162 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 177 transits folded at one period: T0 2455694.23599 ± 0.00438, P 7.6936207 ± 0.00008 d, 227 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-216 b folded, Kepler](figures/Kepler-216_b_kepler_fold.svg)

## Kepler-216 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | 68 | 9.64 | 0.02271 +0.00022 −0.00020 | 89.28 +0.43 −0.41 | 0.245 +0.122 −0.145 | 19.42 +0.51 −0.77 | 6.801 +0.043 −0.042 | 516 +10 −9 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 8 windows (the model integrates over the longer exposure).

**All missions on one line:** 68 times over 4.0 yr; T0 2455648.051593 ± 0.000807, P 17.40666960 ± 3.4e-5 d; χ²ᵣ 1.21, scatter 11.48 min (median error 9.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): 11440 ± 5320 ms/yr (ΔBIC -1.377).

![O − C of Kepler-216 c](figures/Kepler-216_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-216 c folded, Kepler](figures/Kepler-216_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-216 b, Kepler-216 c subtracted; 71,065 points over 246.344 d, white noise 11070 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6728681 d | 694.4 | 2.13 | 5.536 | 150 | candidate |
| 2.136391 d | 1435 | 1.54 | 5.52 | 49 | candidate |
| 3.696517 d | 3146 | 0.549 | 5.457 | 27 | candidate |
| 4.272767 d | 1933 | 1.62 | 5.269 | 24 | alias |
| 4.072472 d | 2256 | 1.13 | 5.265 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-216 b, Kepler-216 c subtracted; 273,820 points over 1459.45 d, white noise 181 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.770296 d | 40.55 | 3.02 | 5.918 | 140 | alias |
| 4.684611 d | 49.4 | 1.09 | 5.9 | 80 | alias |
| 5.988779 d | 54.79 | 0.985 | 5.55 | 30 | candidate |
| 3.597415 d | 49.85 | 0.706 | 5.528 | 42 | alias |
| 3.812365 d | 41.91 | 0.96 | 5.269 | 40 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

