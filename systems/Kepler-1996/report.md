# Kepler-1996

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164892125 | 5 | 2 min | 80,684 | 2460313 to 2460559 |
| Kepler | kplr009758089 | 17 | 29 min, 59 s | 166,991 | 2454965 to 2456424 |

## Kepler-1996 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | folded (SNR 26.2) | — | 0.02360 +0.00064 −0.00061 | 89.39 +0.08 −0.08 | 0.566 +0.052 −0.056 | 53.61 +2.05 −2.07 | 3.934 +0.090 −0.090 | 557 +31 −28 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455695.69189 ± 0.00341, P 32.3759779 ± 0.000262 d, 535 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1996 b folded, Kepler](figures/Kepler-1996_b_kepler_fold.svg)

## Kepler-1996 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 12 | 9.79 | 0.03158 +0.00083 −0.00080 | 89.82 +0.09 −0.06 | 0.332 +0.097 −0.165 | 109.17 +3.88 −4.15 | 6.337 +0.125 −0.120 | 997 +53 −50 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 12 times over 3.8 yr; T0 2455752.278654 ± 0.002330, P 92.72961789 ± 4.6e-4 d; χ²ᵣ 1.593, scatter 11.33 min (median error 9.79 min). No flag.

No period stands out in the O − C.

Period change (not significant): 60240 ± 75100 ms/yr (ΔBIC 1.461).

![O − C of Kepler-1996 c](figures/Kepler-1996_c_oc.svg)

**Velocities:** no velocities.

![Kepler-1996 c folded, Kepler](figures/Kepler-1996_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1996 b, Kepler-1996 c subtracted; 80,230 points over 246.343 d, white noise 17090 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.547176 d | 6201 | 0.749 | 5.734 | 14 | candidate |
| 8.007415 d | 4119 | 1.73 | 5.599 | 13 | candidate |
| 1.586663 d | 2611 | 0.799 | 5.503 | 67 | candidate |
| 0.8115883 d | 1695 | 0.915 | 5.455 | 137 | candidate |
| 0.6223284 d | 2145 | 0.388 | 5.137 | 179 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1996 b, Kepler-1996 c subtracted; 166,335 points over 1459.45 d, white noise 298.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.43423 d | 198.4 | 0.933 | 6.541 | 5 | candidate |
| 17.32823 d | 101.9 | 3.01 | 5.931 | 66 | alias |
| 22.64801 d | 175.2 | 1.38 | 5.893 | 40 | alias |
| 9.091152 d | 69.57 | 3.14 | 5.753 | 125 | alias |
| 20.72542 d | 90.76 | 3.71 | 5.652 | 59 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

