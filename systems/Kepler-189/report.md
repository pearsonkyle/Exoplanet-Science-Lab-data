# Kepler-189

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158494327 | 2 | 2 min | 34,803 | 2460507 to 2460559 |
| Kepler | kplr008355239 | 17 | 29 min, 59 s | 162,442 | 2454965 to 2456391 |

## Kepler-189 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | folded (SNR 17.3) | — | 0.01446 +0.00041 −0.00042 | 89.67 +0.23 −0.30 | 0.139 +0.125 −0.096 | 23.93 +0.70 −0.62 | 3.315 +0.085 −0.102 | 209 +12 −12 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455681.70203 ± 0.00282, P 10.3999266 ± 0.0000712 d, 205 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-189 b folded, Kepler](figures/Kepler-189_b_kepler_fold.svg)

## Kepler-189 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 61 | 9.3 | 0.02977 +0.00059 −0.00059 | 89.28 +0.15 −0.12 | 0.482 +0.062 −0.083 | 38.27 +1.50 −1.34 | 3.657 +0.069 −0.071 | 886 +36 −35 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 61 times over 3.8 yr; T0 2455628.549617 ± 0.000889, P 20.13492586 ± 4.4e-5 d; χ²ᵣ 1.242, scatter 10.58 min (median error 9.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1311 ± 7150 ms/yr (ΔBIC 4.069).

![O − C of Kepler-189 c](figures/Kepler-189_c_oc.svg)

**Velocities:** no velocities.

![Kepler-189 c folded, Kepler](figures/Kepler-189_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-189 b, Kepler-189 c subtracted; 34,635 points over 52.6508 d, white noise 14270 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8015476 d | 4761 | 0.24 | 5.702 | 59 | candidate |
| 9.448524 d | 7730 | 0.774 | 5.32 | 6 | candidate |
| 2.485905 d | 5620 | 0.458 | 5.284 | 19 | candidate |
| 5.110412 d | 7085 | 0.579 | 5.147 | 9 | candidate |
| 1.037539 d | 3580 | 0.439 | 5.121 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-189 b, Kepler-189 c subtracted; 161,901 points over 1426.42 d, white noise 294 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.740149 d | 130 | 0.82 | 6.108 | 9 | candidate |
| 39.00549 d | 186.7 | 1.8 | 5.95 | 31 | alias |
| 6.080177 d | 65.81 | 1.78 | 5.446 | 200 | alias |
| 2.016485 d | 70.63 | 0.504 | 5.346 | 35 | candidate |
| 6.78795 d | 92.31 | 0.924 | 5.19 | 11 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

