# Kepler-298

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48217868 | 4 | 2 min | 63,379 | 2460340 to 2460559 |
| Kepler | kplr011176127 | 16 | 29 min, 59 s | 113,177 | 2454965 to 2456424 |

## Kepler-298 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 33.8) | — | 0.03163 +0.00070 −0.00073 | 88.40 +0.13 −0.12 | 0.718 +0.028 −0.036 | 25.72 +0.91 −0.90 | 2.311 +0.056 −0.049 | 1000 +45 −46 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 128 transits folded at one period: T0 2455697.97484 ± 0.0019, P 10.4755154 ± 0.0000473 d, 880 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-298 b folded, Kepler](figures/Kepler-298_b_kepler_fold.svg)

## Kepler-298 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 17.2) | — | 0.73130 +0.05382 −0.14128 | 87.67 +0.18 −0.11 | 1.691 +0.054 −0.142 | 41.00 +1.18 −0.82 | 1.571 +0.077 −0.084 | 534798 +81620 −186677 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455687.65862 ± 0.0015, P 22.9288699 ± 0.0000818 d, 747 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-298 c folded, Kepler](figures/Kepler-298_c_kepler_fold.svg)

## Kepler-298 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | 12 | 11.4 | 0.04234 +0.00108 −0.00110 | 89.56 +0.03 −0.03 | 0.754 +0.027 −0.029 | 98.15 +3.12 −3.29 | 4.341 +0.123 −0.114 | 1792 +93 −92 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 12 times over 3.6 yr; T0 2455791.986233 ± 0.002230, P 77.47338660 ± 4.5e-4 d; χ²ᵣ 0.8873, scatter 10.22 min (median error 11.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -86730 ± 80600 ms/yr (ΔBIC 1.326).

![O − C of Kepler-298 d](figures/Kepler-298_d_oc.svg)

**Velocities:** no velocities.

![Kepler-298 d folded, Kepler](figures/Kepler-298_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-298 b, Kepler-298 c, Kepler-298 d subtracted; 63,009 points over 219.425 d, white noise 24860 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.503167 d | 8807 | 0.947 | 5.997 | 13 | candidate |
| 54.95464 d | 13240 | 2.83 | 5.621 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 3.563217 d | 9315 | 0.387 | 5.613 | 26 | candidate |
| 2.248119 d | 6260 | 0.53 | 5.384 | 38 | candidate |
| 2.035498 d | 7221 | 0.355 | 5.289 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-298 b, Kepler-298 c, Kepler-298 d subtracted; 112,815 points over 1459.45 d, white noise 543.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.433548 d | 145 | 0.343 | 5.923 | 25 | candidate |
| 11.77007 d | 217.3 | 1.17 | 5.761 | 44 | candidate |
| 0.8157352 d | 144.5 | 0.184 | 5.675 | 44 | alias |
| 28.61255 d | 216.7 | 2.69 | 5.499 | 44 | alias |
| 2.436221 d | 139.2 | 0.522 | 5.365 | 14 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

