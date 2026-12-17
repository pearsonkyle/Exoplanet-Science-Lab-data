# Kepler-315

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007703955 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-315 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 14 | 12 | 16.8 | 0.03005 +0.00075 −0.00071 | 89.67 +0.09 −0.07 | 0.485 +0.072 −0.114 | 83.24 +4.68 −3.85 | 8.018 +0.171 −0.163 | 903 +45 −42 | ok, 12 windows |

**All missions on one line:** 12 times over 3.4 yr; T0 2455597.352263 ± 0.009020, P 96.10795812 ± 2.3e-3 d; χ²ᵣ 7.823, scatter 43.06 min (median error 16.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1097000 ± 412000 ms/yr (ΔBIC -53.08).

![O − C of Kepler-315 b](figures/Kepler-315_b_oc.svg)

**Velocities:** no velocities.

![Kepler-315 b folded, Kepler](figures/Kepler-315_b_kepler_fold.svg)

## Kepler-315 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | 5 | 24.8 | 0.03254 +0.00130 −0.00125 | 89.71 +0.02 −0.02 | 0.815 +0.026 −0.038 | 162.79 +8.11 −7.70 | 7.902 +0.438 −0.332 | 1059 +86 −80 | ok, 5 windows |

**All missions on one line:** 5 times over 2.9 yr; T0 2455515.023760 ± 0.009940, P 265.47690066 ± 6.8e-3 d; χ²ᵣ 1.851, scatter 23.55 min (median error 24.8 min). No flag.

![O − C of Kepler-315 c](figures/Kepler-315_c_oc.svg)

**Velocities:** no velocities.

![Kepler-315 c folded, Kepler](figures/Kepler-315_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-315 b, Kepler-315 c subtracted; 64,571 points over 1459.45 d, white noise 400 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.60726 d | 166.3 | 5.44 | 5.438 | 21 | candidate |
| 32.80624 d | 222 | 1.48 | 5.433 | 40 | candidate |
| 36.09534 d | 260.7 | 1.16 | 5.408 | 11 | alias |
| 1.408967 d | 72.85 | 0.564 | 5.249 | 0 |  (0 transits with data) |
| 5.407195 d | 118.5 | 0.81 | 5.21 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

