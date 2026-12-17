# Kepler-690

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004664847 | 13 | 29 min | 50,189 | 2455003 to 2456424 |

## Kepler-690 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 134 | 131 | 7.23 | 0.04702 +0.00209 −0.00175 | 87.89 +1.33 −1.16 | 0.544 +0.163 −0.311 | 14.71 +2.20 −2.27 | 3.616 +0.083 −0.066 | 2211 +201 −162 | ok, 131 windows |

**All missions on one line:** 131 times over 3.8 yr; T0 2455697.577449 ± 0.000453, P 7.74809546 ± 8.2e-6 d; χ²ᵣ 1.134, scatter 8.075 min (median error 7.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1268 ± 1410 ms/yr (ΔBIC 3.953).

![O − C of Kepler-690 b](figures/Kepler-690_b_oc.svg)

**Velocities:** no velocities.

![Kepler-690 b folded, Kepler](figures/Kepler-690_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-690 b subtracted; 50,015 points over 1421.19 d, white noise 557.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.113592 d | 188.2 | 0.203 | 5.371 | 0 |  (0 transits with data) |
| 6.588759 d | 164.6 | 1.13 | 5.09 | 46 | alias |
| 3.893449 d | 135.9 | 0.953 | 4.914 | 0 |  (0 transits with data) |
| 0.6022866 d | 97.81 | 0.283 | 4.875 | 0 |  (0 transits with data) |
| 4.461334 d | 145.6 | 0.911 | 4.777 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

