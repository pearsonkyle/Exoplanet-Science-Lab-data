# Kepler-816

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004164994 | 11 | 29 min | 41,985 | 2455185 to 2456424 |

## Kepler-816 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 84 | 84 | 1.7 | 0.10228 +0.00147 −0.00087 | 89.52 +0.30 −0.33 | 0.194 +0.125 −0.119 | 23.08 +0.40 −0.67 | 3.772 +0.025 −0.024 | 10462 +302 −178 | ok, 84 windows |

**All missions on one line:** 84 times over 3.4 yr; T0 2455823.491934 ± 0.000162, P 10.50682588 ± 4.6e-6 d; χ²ᵣ 1.6, scatter 2.404 min (median error 1.7 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 169.1 ± 867 ms/yr (ΔBIC 4.37).

![O − C of Kepler-816 b](figures/Kepler-816_b_oc.svg)

**Velocities:** no velocities.

![Kepler-816 b folded, Kepler](figures/Kepler-816_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-816 b subtracted; 41,852 points over 1238.54 d, white noise 697.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.118699 d | 422.6 | 0.71 | 6.52 | 0 |  (0 transits with data) |
| 3.063332 d | 238.4 | 0.58 | 5.709 | 0 |  (0 transits with data) |
| 7.26783 d | 379.5 | 0.5 | 5.577 | 0 |  (0 transits with data) |
| 35.74616 d | 439.7 | 1.91 | 5.425 | 23 | candidate |
| 2.176188 d | 196.9 | 0.519 | 5.315 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

