# Kepler-572

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350738817 | 7 | 2 min | 115,723 | 2460313 to 2460584 |
| Kepler | kplr012061222 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-572 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | 74 | 8.63 | 0.02978 +0.00061 −0.00063 | 89.55 +0.28 −0.23 | 0.275 +0.123 −0.166 | 35.21 +1.10 −1.38 | 3.698 +0.055 −0.056 | 887 +37 −37 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 74 times over 3.9 yr; T0 2455644.651765 ± 0.000707, P 17.20520836 ± 2.9e-5 d; χ²ᵣ 1.075, scatter 10.95 min (median error 8.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8482 ± 4970 ms/yr (ΔBIC 1.177).

![O − C of Kepler-572 b](figures/Kepler-572_b_oc.svg)

**Velocities:** no velocities.

![Kepler-572 b folded, Kepler](figures/Kepler-572_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-572 b subtracted; 115,076 points over 271.472 d, white noise 13710 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.06896 d | 7135 | 8.37 | 6.885 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 10.63505 d | 2538 | 2.89 | 5.892 | 16 | candidate (one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 5.319022 d | 2612 | 1.45 | 5.843 | 29 | candidate |
| 5.677942 d | 1613 | 3.95 | 5.757 | 29 | alias |
| 13.6392 d | 2112 | 7.17 | 5.729 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-572 b subtracted; 64,597 points over 1459.45 d, white noise 280.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5043285 d | 50.45 | 0.242 | 5.796 | 0 |  (0 transits with data) |
| 2.678474 d | 66.98 | 0.706 | 5.719 | 0 |  (0 transits with data) |
| 3.748702 d | 68.58 | 0.933 | 5.668 | 0 |  (0 transits with data) |
| 9.825163 d | 108.9 | 0.967 | 5.612 | 0 |  (0 transits with data) |
| 6.270192 d | 50.53 | 2.57 | 5.38 | 214 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

