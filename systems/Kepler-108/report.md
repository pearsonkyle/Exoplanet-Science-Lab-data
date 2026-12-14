# Kepler-108

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009471974 | 25 | 29 min, 59 s | 629,587 | 2454965 to 2456424 |

## Kepler-108 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 25 | 24 | 2.38 | 0.03958 +0.00025 −0.00032 | 88.45 +0.10 −0.08 | 0.685 +0.019 −0.025 | 25.29 +0.78 −0.61 | 11.621 +0.049 −0.051 | 1566 +20 −25 | ok, 24 windows |

Kepler fit: Short cadence binned to 300 s in 8 windows (the model integrates over the longer exposure).

**All missions on one line:** 24 times over 3.9 yr; T0 2455712.670444 ± 0.000567, P 49.18394535 ± 6.2e-5 d; χ²ᵣ 2.666, scatter 4.41 min (median error 2.38 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3180 ± 10700 ms/yr (ΔBIC 2.942).

![O − C of Kepler-108 b](figures/Kepler-108_b_oc.svg)

![Kepler-108 b folded, Kepler](figures/Kepler-108_b_kepler_fold.svg)

## Kepler-108 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 4.01 | 0.03426 +0.00047 −0.00050 | 89.32 +0.05 −0.05 | 0.766 +0.023 −0.027 | 64.83 +3.06 −2.76 | 15.585 +0.121 −0.132 | 1174 +32 −34 | ok, 6 windows |

**All missions on one line:** 6 times over 3.1 yr; T0 2455526.320409 ± 0.001770, P 190.32105864 ± 1.0e-3 d; χ²ᵣ 2.243, scatter 4.66 min (median error 4.01 min). No flag.

![O − C of Kepler-108 c](figures/Kepler-108_c_oc.svg)

![Kepler-108 c folded, Kepler](figures/Kepler-108_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-108 b, Kepler-108 c subtracted; 627,788 points over 1459.45 d, white noise 98.78 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.314577 d | 20.53 | 1.85 | 6.343 | 346 | candidate |
| 26.91875 d | 44.04 | 3.27 | 6.33 | 46 | candidate |
| 41.35064 d | 41.74 | 6.31 | 6.24 | 26 | unstable (one transit deviates (epoch 25, 5.8σ; another planet's transit or a gap's edge?)) |
| 2.581334 d | 8.486 | 8.76 | 6.192 | 455 | alias |
| 0.5654451 d | 8.2 | 1.87 | 6.178 | 2033 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

