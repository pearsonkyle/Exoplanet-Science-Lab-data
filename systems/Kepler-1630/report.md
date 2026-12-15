# Kepler-1630

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007978202 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1630 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 9.12 | 0.03476 +0.00101 −0.00112 | 89.91 +0.02 −0.02 | 0.624 +0.057 −0.092 | 374.99 +27.65 −22.03 | 8.576 +0.193 −0.164 | 1208 +71 −77 | ok, 3 windows |

**All missions on one line:** 3 times over 2.8 yr; T0 2455619.728457 ± 0.004800, P 510.00268923 ± 6.3e-3 d; χ²ᵣ 1.615, scatter 6.779 min (median error 9.12 min). No flag.

![O − C of Kepler-1630 b](figures/Kepler-1630_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1630 b folded, Kepler](figures/Kepler-1630_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1630 b subtracted; 64,581 points over 1459.45 d, white noise 206 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.38561 d | 81.84 | 1.27 | 6.211 | 64 | alias |
| 5.692799 d | 56.97 | 1.27 | 6.137 | 132 | candidate |
| 44.47638 d | 129.9 | 1.92 | 6.118 | 29 | candidate |
| 65.97423 d | 177.6 | 1.44 | 6.117 | 19 | candidate |
| 8.974676 d | 70.95 | 1.23 | 5.898 | 70 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

