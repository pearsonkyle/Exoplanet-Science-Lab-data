# Kepler-1018

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009072190 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1018 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 27 | 24 | 13.5 | 0.02681 +0.00062 −0.00056 | 89.79 +0.14 −0.22 | 0.217 +0.200 −0.143 | 60.24 +1.85 −3.68 | 6.215 +0.118 −0.106 | 719 +34 −30 | ok, 24 windows |

**All missions on one line:** 24 times over 3.9 yr; T0 2455607.787766 ± 0.002050, P 49.10119486 ± 2.3e-4 d; χ²ᵣ 1.155, scatter 16.64 min (median error 13.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 42990 ± 42800 ms/yr (ΔBIC 2.012).

![O − C of Kepler-1018 b](figures/Kepler-1018_b_oc.svg)

![Kepler-1018 b folded, Kepler](figures/Kepler-1018_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1018 b subtracted; 64,552 points over 1459.45 d, white noise 326.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.87086 d | 196.9 | 1.88 | 5.845 | 30 | candidate |
| 41.69268 d | 197.4 | 1.56 | 5.405 | 30 | candidate |
| 4.011887 d | 89.54 | 0.713 | 5.321 | 0 |  (0 transits with data) |
| 4.571487 d | 93.89 | 0.717 | 5.315 | 0 |  (0 transits with data) |
| 23.16817 d | 153.2 | 1.39 | 5.264 | 46 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

