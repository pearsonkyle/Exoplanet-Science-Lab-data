# Kepler-1989

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008162789 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1989 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 134 | 130 | 6.1 | 0.03914 +0.00205 −0.00231 | 88.06 +1.36 −0.80 | 0.667 +0.123 −0.409 | 19.67 +5.58 −3.24 | 3.151 +0.085 −0.075 | 1532 +164 −175 | ok, 130 windows |

**All missions on one line:** 130 times over 3.9 yr; T0 2455726.433470 ± 0.000388, P 10.16102952 ± 9.9e-6 d; χ²ᵣ 1.06, scatter 6.686 min (median error 6.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 423.9 ± 1670 ms/yr (ΔBIC 4.799).

![O − C of Kepler-1989 b](figures/Kepler-1989_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1989 b folded, Kepler](figures/Kepler-1989_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1989 b subtracted; 64,568 points over 1459.45 d, white noise 344.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Listed: 5.410343 d (109.1 ppm, SNR 9.52, 246 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.410343 d | 109.1 | 2.25 | 9.52 | 246 | threshold |
| 10.82074 d | 102.1 | 2.84 | 7.018 | 122 | alias |
| 16.23074 d | 124.3 | 2.66 | 6.634 | 78 | alias |
| 2.705273 d | 64.7 | 1.46 | 6.493 | 470 | alias (odd/even depths differ by 5.5σ; odd/even depths differ by 5.3σ (119 and 12 ppm): an eclipsing binary at 5.4105 d?) |
| 5.796846 d | 75.7 | 1.93 | 5.887 | 229 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
