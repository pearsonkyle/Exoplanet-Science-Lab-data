# Kepler-1333

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005881813 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1333 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | 11 | 14.7 | 0.02919 +0.00111 −0.00130 | 89.62 +0.11 −0.10 | 0.687 +0.080 −0.143 | 104.21 +14.74 −11.44 | 6.177 +0.193 −0.206 | 852 +66 −74 | ok, 11 windows |

**All missions on one line:** 11 times over 3.6 yr; T0 2455681.556910 ± 0.003270, P 109.64620369 ± 8.3e-4 d; χ²ᵣ 1.334, scatter 16.87 min (median error 14.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 124800 ± 151000 ms/yr (ΔBIC 1.49).

![O − C of Kepler-1333 b](figures/Kepler-1333_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1333 b folded, Kepler](figures/Kepler-1333_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1333 b subtracted; 64,592 points over 1459.45 d, white noise 365.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.61578 d | 163.9 | 1.52 | 7.488 | 110 | threshold |
| 23.23135 d | 187.6 | 1.44 | 5.972 | 50 | alias |
| 8.907943 d | 139.8 | 0.96 | 5.911 | 0 |  (0 transits with data) |
| 17.49379 d | 171.8 | 1.2 | 5.729 | 32 | candidate |
| 25.7417 d | 199.2 | 1.26 | 5.598 | 27 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

