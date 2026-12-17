# Kepler-891

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005184584 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-891 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 24 | 24 | 3.61 | 0.06000 +0.00063 −0.00064 | 89.07 +0.06 −0.06 | 0.801 +0.017 −0.021 | 49.22 +2.05 −1.80 | 5.753 +0.072 −0.067 | 3600 +75 −77 | ok, 24 windows |

**All missions on one line:** 24 times over 3.8 yr; T0 2455677.044754 ± 0.000600, P 53.44942953 ± 7.7e-5 d; χ²ᵣ 1.413, scatter 4.261 min (median error 3.61 min). No flag.

No period stands out in the O − C.

Period change (not significant): -19130 ± 13300 ms/yr (ΔBIC 0.2578).

![O − C of Kepler-891 b](figures/Kepler-891_b_oc.svg)

**Velocities:** no velocities.

![Kepler-891 b folded, Kepler](figures/Kepler-891_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-891 b subtracted; 64,557 points over 1459.45 d, white noise 379.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.746584 d | 100.1 | 0.377 | 5.719 | 0 |  (0 transits with data) |
| 6.493373 d | 109.5 | 1.05 | 5.373 | 29 | candidate |
| 37.0345 d | 151.1 | 2.96 | 5.301 | 37 | candidate |
| 35.04547 d | 190.7 | 1.85 | 5.238 | 37 | candidate |
| 12.72405 d | 97.27 | 2.62 | 5.227 | 100 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

