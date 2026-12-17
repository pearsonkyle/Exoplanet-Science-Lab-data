# Kepler-924

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005183357 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-924 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 22 | 21 | 18.4 | 0.01941 +0.00045 −0.00047 | 89.51 +0.19 −0.16 | 0.436 +0.105 −0.150 | 50.78 +3.04 −2.97 | 8.443 +0.167 −0.155 | 377 +18 −18 | ok, 21 windows |

**All missions on one line:** 21 times over 3.8 yr; T0 2455801.661387 ± 0.002540, P 61.03728860 ± 3.7e-4 d; χ²ᵣ 0.8159, scatter 16.56 min (median error 18.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -110400 ± 68000 ms/yr (ΔBIC 0.4121).

![O − C of Kepler-924 b](figures/Kepler-924_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-924 b folded, Kepler](figures/Kepler-924_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-924 b subtracted; 64,581 points over 1459.45 d, white noise 185.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.98502 d | 90.13 | 2.65 | 5.889 | 35 | candidate |
| 1.540282 d | 41.23 | 0.476 | 5.738 | 0 |  (0 transits with data) |
| 2.001664 d | 41 | 0.611 | 5.674 | 0 |  (0 transits with data) |
| 14.23426 d | 77.4 | 1.18 | 5.529 | 35 | candidate |
| 5.851965 d | 50.63 | 1.09 | 5.5 | 49 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

