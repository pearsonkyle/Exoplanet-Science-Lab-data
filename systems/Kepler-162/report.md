# Kepler-162

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273036401 | 4 | 2 min | 74,623 | 2460313 to 2460559 |
| Kepler | kplr007977197 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-162 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 197 | folded (SNR 20.8) | — | 0.01187 +0.00033 −0.00038 | 87.88 +0.47 −0.36 | 0.509 +0.066 −0.097 | 13.73 +0.61 −0.54 | 3.375 +0.093 −0.092 | 141 +8 −9 | ok, 192 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 210 transits folded at one period: T0 2455693.70440 ± 0.00283, P 6.9198983 ± 0.0000464 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-162 b folded, Kepler](figures/Kepler-162_b_kepler_fold.svg)

## Kepler-162 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | 69 | 7.14 | 0.03078 +0.00035 −0.00040 | 88.30 +0.10 −0.11 | 0.803 +0.019 −0.020 | 27.02 +1.08 −1.13 | 3.560 +0.052 −0.049 | 947 +22 −25 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 69 times over 3.9 yr; T0 2455683.726029 ± 0.000751, P 19.44639606 ± 3.5e-5 d; χ²ᵣ 1.657, scatter 10.83 min (median error 7.14 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 2027 ± 5670 ms/yr (ΔBIC 4.022).

![O − C of Kepler-162 c](figures/Kepler-162_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-162 c folded, Kepler](figures/Kepler-162_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-162 b, Kepler-162 c subtracted; 74,309 points over 246.344 d, white noise 12430 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.52062 d | 3937 | 1.32 | 6.043 | 13 | candidate |
| 2.362696 d | 1589 | 1.8 | 5.437 | 46 | candidate |
| 8.886699 d | 3070 | 1.77 | 5.233 | 12 | candidate |
| 14.18036 d | 3834 | 1.63 | 5.208 | 8 | candidate (single event: one transit carries 52% of the SNR²) |
| 3.356364 d | 2928 | 0.696 | 5.206 | 32 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-162 b, Kepler-162 c subtracted; 64,570 points over 1459.45 d, white noise 202.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.311876 d | 72.37 | 0.446 | 5.945 | 0 |  (0 transits with data) |
| 15.38269 d | 63.14 | 2.31 | 5.55 | 89 | alias |
| 4.667221 d | 63.07 | 0.715 | 5.544 | 0 |  (0 transits with data) |
| 0.6994297 d | 44.32 | 0.211 | 5.443 | 0 |  (0 transits with data) |
| 1.371058 d | 40.71 | 0.472 | 5.322 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

