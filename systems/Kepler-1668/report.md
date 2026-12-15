# Kepler-1668

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009480310 | 11 | 29 min | 41,904 | 2455185 to 2456424 |

## Kepler-1668 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 59 | 55 | 10.2 | 0.03983 +0.00091 −0.00102 | 88.91 +0.39 −0.30 | 0.490 +0.097 −0.153 | 25.82 +1.93 −1.69 | 4.190 +0.075 −0.071 | 1586 +73 −80 | ok, 55 windows |

**All missions on one line:** 55 times over 3.3 yr; T0 2455782.787773 ± 0.001010, P 15.43397216 ± 4.3e-5 d; χ²ᵣ 1.161, scatter 13.53 min (median error 10.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10300 ± 9160 ms/yr (ΔBIC 2.537).

![O − C of Kepler-1668 b](figures/Kepler-1668_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1668 b folded, Kepler](figures/Kepler-1668_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1668 b subtracted; 41,745 points over 1238.54 d, white noise 550.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.65976 d | 669 | 1.47 | 5.6 | 8 | candidate |
| 2.38432 d | 162 | 0.52 | 5.092 | 0 |  (0 transits with data) |
| 11.60862 d | 286.8 | 0.701 | 4.827 | 0 |  (0 transits with data) |
| 5.266962 d | 179.3 | 0.809 | 4.732 | 0 |  (0 transits with data) |
| 2.633508 d | 175.1 | 0.415 | 4.599 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

