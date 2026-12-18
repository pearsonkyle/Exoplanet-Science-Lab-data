# Kepler-890

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007951018 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-890 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 27 | 27 | 1.99 | 0.07330 +0.00052 −0.00053 | 89.33 +0.05 −0.04 | 0.612 +0.024 −0.028 | 51.99 +1.21 −1.19 | 6.841 +0.034 −0.036 | 5373 +76 −77 | ok, 27 windows |

**All missions on one line:** 27 times over 3.9 yr; T0 2455727.929041 ± 0.000275, P 52.75878437 ± 3.5e-5 d; χ²ᵣ 0.9786, scatter 2.062 min (median error 1.99 min). No flag.

No period stands out in the O − C.

Period change (not significant): -7145 ± 5530 ms/yr (ΔBIC 1.627).

![O − C of Kepler-890 b](figures/Kepler-890_b_oc.svg)

**Velocities:** no velocities.

![Kepler-890 b folded, Kepler](figures/Kepler-890_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-890 b subtracted; 64,583 points over 1459.45 d, white noise 340.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.51407 d | 219.3 | 2.23 | 5.799 | 23 | residue |
| 6.814039 d | 110.9 | 1.04 | 5.792 | 19 | candidate |
| 25.63584 d | 159 | 1.97 | 5.766 | 50 | candidate |
| 2.24338 d | 82.79 | 0.603 | 5.73 | 0 |  (0 transits with data) |
| 27.25652 d | 125.6 | 3 | 5.538 | 47 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

