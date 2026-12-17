# Kepler-616

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271355361 | 2 | 2 min | 33,734 | 2460507 to 2460559 |
| Kepler | kplr009958962 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-616 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.43) | — | — | — | — | — | — | — | not run |
| Kepler | 133 | folded (SNR 39.4) | — | 0.02219 +0.00082 −0.00066 | 88.63 +0.79 −0.57 | 0.490 +0.136 −0.258 | 20.63 +2.41 −2.07 | 3.313 +0.057 −0.052 | 492 +37 −29 | ok, 133 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 146 transits folded at one period: T0 2455694.62119 ± 0.00282, P 9.9975704 ± 0.0000668 d, 478 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-616 b folded, Kepler](figures/Kepler-616_b_kepler_fold.svg)

## Kepler-616 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 13 | 12.1 | 0.03250 +0.00137 −0.00120 | 89.67 +0.17 −0.14 | 0.512 +0.139 −0.240 | 90.05 +10.30 −10.24 | 6.884 +0.153 −0.161 | 1057 +91 −77 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.7 yr; T0 2455674.377631 ± 0.006800, P 90.41250532 ± 1.3e-3 d; χ²ᵣ 8.145, scatter 55.52 min (median error 12.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 143500 ± 231000 ms/yr (ΔBIC -0.5762).

![O − C of Kepler-616 c](figures/Kepler-616_c_oc.svg)

**Velocities:** no velocities.

![Kepler-616 c folded, Kepler](figures/Kepler-616_c_kepler_fold.svg)

## Kepler-616 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 13.8) | — | 0.01634 +0.00082 −0.00083 | 89.07 +0.36 −0.27 | 0.622 +0.096 −0.190 | 38.54 +5.07 −4.13 | 4.079 +0.155 −0.161 | 267 +27 −26 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 57 transits folded at one period: T0 2455695.55492 ± 0.00353, P 25.5335048 ± 0.000214 d, 241 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-616 d folded, Kepler](figures/Kepler-616_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-616 b, Kepler-616 c, Kepler-616 d subtracted; 33,559 points over 52.6541 d, white noise 20770 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.345743 d | 13010 | 0.497 | 5.583 | 8 | candidate |
| 2.181197 d | 6606 | 0.576 | 5.144 | 23 | candidate |
| 13.70672 d | 10220 | 2.61 | 5 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 1.317175 d | 3965 | 0.91 | 4.872 | 36 | candidate |
| 3.919378 d | 9891 | 0.584 | 4.842 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-616 b, Kepler-616 c, Kepler-616 d subtracted; 64,564 points over 1459.45 d, white noise 315.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.06759 d | 291.3 | 4.77 | 12.71 | 26 | residue (inconsistent depths: χ²/dof 2.5) |
| 17.02324 d | 96.92 | 6.08 | 8.231 | 76 | residue (inconsistent depths: χ²/dof 2.8) |
| 29.94399 d | 102.2 | 7.06 | 7.268 | 45 | threshold (inconsistent depths: χ²/dof 2.9) |
| 68.0968 d | 148.8 | 7.24 | 7.191 | 20 | residue (inconsistent depths: χ²/dof 5.4) |
| 18.56977 d | 97.64 | 4.33 | 6.793 | 74 | candidate (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

