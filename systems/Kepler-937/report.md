# Kepler-937

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009896558 | 12 | 29 min | 44,472 | 2454965 to 2456424 |

## Kepler-937 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | 11 | 13.5 | 0.02914 +0.00064 −0.00060 | 89.75 +0.17 −0.17 | 0.241 +0.144 −0.157 | 54.67 +1.48 −2.39 | 9.438 +0.161 −0.161 | 849 +38 −35 | ok, 11 windows |

**All missions on one line:** 11 times over 3.7 yr; T0 2455572.548298 ± 0.002750, P 67.66899966 ± 4.2e-4 d; χ²ᵣ 0.6511, scatter 11.33 min (median error 13.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 103900 ± 92000 ms/yr (ΔBIC 1.124).

![O − C of Kepler-937 b](figures/Kepler-937_b_oc.svg)

**Velocities:** velocity search incomplete.

![Kepler-937 b folded, Kepler](figures/Kepler-937_b_kepler_fold.svg)

## Kepler-937 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | not recovered (fold SNR 6.24) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.24; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-937 b, Kepler-937 c subtracted; 44,303 points over 1459.45 d, white noise 360.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.032589 d | 93.84 | 0.296 | 5.357 | 0 |  (0 transits with data) |
| 0.9211905 d | 56.64 | 0.688 | 5.236 | 0 |  (0 transits with data) |
| 56.72818 d | 219.2 | 2.5 | 5.106 | 17 | candidate |
| 48.968 d | 213.8 | 2.28 | 5.043 | 19 | candidate |
| 5.286658 d | 112 | 0.91 | 4.996 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

