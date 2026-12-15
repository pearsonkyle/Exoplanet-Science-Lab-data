# Kepler-164

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158561894 | 5 | 2 min | 78,900 | 2460313 to 2460559 |
| Kepler | kplr010460984 | 18 | 29 min, 59 s | 197,688 | 2454965 to 2456424 |

## Kepler-164 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 254 | folded (SNR 15.9) | — | 0.01281 +0.01062 −0.00291 | 85.87 +0.55 −0.58 | 0.869 +0.125 −0.095 | 12.20 +0.53 −0.48 | 1.649 +0.390 −0.856 | 164 +385 −66 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 274 transits folded at one period: T0 2455695.73586 ± 0.00157, P 5.0350543 ± 0.0000188 d, 125 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-164 b folded, Kepler](figures/Kepler-164_b_kepler_fold.svg)

## Kepler-164 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 51.7) | — | 0.02244 +0.00039 −0.00039 | 88.07 +0.19 −0.17 | 0.686 +0.031 −0.038 | 20.37 +0.98 −0.78 | 3.105 +0.046 −0.038 | 504 +18 −18 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455699.30269 ± 0.00267, P 10.9457694 ± 0.0000694 d, 463 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-164 c folded, Kepler](figures/Kepler-164_c_kepler_fold.svg)

## Kepler-164 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 28.5) | — | 0.02166 +0.00050 −0.00047 | 88.81 +0.07 −0.08 | 0.812 +0.019 −0.021 | 39.16 +1.64 −1.64 | 3.504 +0.071 −0.069 | 469 +22 −20 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455692.45378 ± 0.00299, P 28.9868803 ± 0.000206 d, 383 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-164 d folded, Kepler](figures/Kepler-164_d_kepler_fold.svg)

## Kepler-164 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 10.1 | 0.02957 +0.00071 −0.00070 | 89.45 +0.03 −0.03 | 0.833 +0.016 −0.019 | 86.55 +3.53 −3.30 | 5.069 +0.118 −0.107 | 874 +42 −41 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.6 yr; T0 2455712.079691 ± 0.026300, P 94.90271182 ± 5.7e-3 d; χ²ᵣ 270.6, scatter 113.2 min (median error 10.1 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): 2729000 ± 901000 ms/yr (ΔBIC -2479).

![O − C of Kepler-164 e](figures/Kepler-164_e_oc.svg)

**Velocities:** no useful velocities.

![Kepler-164 e folded, Kepler](figures/Kepler-164_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-164 b, Kepler-164 c, Kepler-164 d, Kepler-164 e subtracted; 78,438 points over 246.343 d, white noise 11860 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.738115 d | 3563 | 0.568 | 5.77 | 25 | alias |
| 2.15866 d | 1920 | 0.931 | 5.644 | 49 | candidate |
| 30.57848 d | 2656 | 4.42 | 5.413 | 5 | unstable |
| 1.54947 d | 1966 | 0.502 | 5.009 | 69 | candidate |
| 2.96867 d | 2259 | 0.582 | 4.56 | 39 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-164 b, Kepler-164 c, Kepler-164 d, Kepler-164 e subtracted; 197,236 points over 1459.45 d, white noise 210.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.45335 d | 111.5 | 3.34 | 6.653 | 30 | residue |
| 35.07298 d | 76.19 | 4.72 | 6.185 | 39 | candidate |
| 1.274028 d | 52.21 | 0.375 | 6.051 | 76 | alias |
| 14.22068 d | 92.54 | 1.25 | 5.922 | 52 | alias |
| 0.9051168 d | 37.23 | 0.499 | 5.868 | 106 | alias (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

