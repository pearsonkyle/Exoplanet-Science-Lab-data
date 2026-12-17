# Kepler-598

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137969066 | 3 | 2 min | 55,051 | 2460340 to 2460559 |
| Kepler | kplr005709725 | 27 | 29 min, 59 s | 772,206 | 2454965 to 2456391 |

## Kepler-598 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 331 | folded (SNR 29.1) | — | 0.01480 +0.00043 −0.00040 | 89.13 +0.57 −0.70 | 0.171 +0.130 −0.111 | 11.15 +0.30 −0.33 | 2.527 +0.058 −0.072 | 219 +13 −12 | ok, 161 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 354 transits folded at one period: T0 2455679.17079 ± 0.00222, P 3.7017610 ± 0.00002 d, 229 ppm in the fold.

Kepler fit: 161 of 321 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-598 b folded, Kepler](figures/Kepler-598_b_kepler_fold.svg)

## Kepler-598 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.34) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 12 | 16.2 | 0.02825 +0.00057 −0.00058 | 89.89 +0.07 −0.09 | 0.178 +0.130 −0.116 | 91.37 +1.92 −2.49 | 7.290 +0.118 −0.105 | 798 +33 −32 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.34; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 12 times over 3.1 yr; T0 2455793.338465 ± 0.002120, P 86.49424028 ± 5.3e-4 d; χ²ᵣ 0.9971, scatter 13.99 min (median error 16.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 73690 ± 98900 ms/yr (ΔBIC 1.929).

![O − C of Kepler-598 c](figures/Kepler-598_c_oc.svg)

**Velocities:** no velocities.

![Kepler-598 c folded, Kepler](figures/Kepler-598_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-598 b, Kepler-598 c subtracted; 54,799 points over 219.427 d, white noise 27930 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.228353 d | 6725 | 0.564 | 6.547 | 63 | alias |
| 20.05294 d | 14770 | 1.48 | 5.883 | 4 | candidate |
| 5.30872 d | 9814 | 0.877 | 5.855 | 15 | candidate |
| 12.70987 d | 19020 | 0.462 | 5.685 | 7 | candidate (single event: one transit carries 51% of the SNR²) |
| 7.762697 d | 13820 | 0.636 | 5.647 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-598 b, Kepler-598 c subtracted; 770,107 points over 1426.42 d, white noise 316.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.8735 d | 363.4 | 1.09 | 7.06 | 9 | alias |
| 2.147683 d | 78.6 | 0.574 | 6.242 | 237 | alias |
| 4.155786 d | 99.7 | 0.658 | 6.144 | 123 | candidate |
| 82.57663 d | 194.6 | 3.07 | 6.103 | 16 | alias |
| 4.488355 d | 73.37 | 1.15 | 5.727 | 166 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

