# Kepler-1701

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006428794 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1701 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 16.4 | 0.02306 +0.00057 −0.00061 | 89.94 +0.04 −0.05 | 0.156 +0.130 −0.109 | 152.51 +3.82 −4.45 | 8.513 +0.176 −0.166 | 532 +26 −28 | ok, 9 windows |

**All missions on one line:** 9 times over 3.7 yr; T0 2455880.487710 ± 0.005050, P 169.13135890 ± 2.0e-3 d; χ²ᵣ 1.982, scatter 40.22 min (median error 16.4 min). No flag.

Period change (not significant): 334700 ± 344000 ms/yr (ΔBIC 0.3198).

![O − C of Kepler-1701 b](figures/Kepler-1701_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1701 b folded, Kepler](figures/Kepler-1701_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1701 b subtracted; 64,546 points over 1459.45 d, white noise 239.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.77406 d | 238 | 1.47 | 6.352 | 18 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 11, 5.7σ; another planet's transit or a gap's edge?)) |
| 19.82738 d | 138.3 | 1.13 | 6.321 | 20 | candidate |
| 5.57941 d | 87.2 | 0.765 | 6.253 | 0 |  (0 transits with data) |
| 10.43582 d | 115.6 | 0.805 | 6.113 | 0 |  (0 transits with data) |
| 24.71994 d | 102.5 | 2.53 | 6.042 | 50 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

