# Kepler-118

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006152974 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-118 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 176 | folded (SNR 15.7) | — | 0.01582 +0.00168 −0.00122 | 87.32 +1.74 −2.05 | 0.689 +0.172 −0.365 | 14.77 +4.35 −4.42 | 2.922 +0.170 −0.163 | 250 +56 −37 | ok, 170 windows |

Kepler: too shallow to time transit by transit; all 193 transits folded at one period: T0 2455694.82774 ± 0.00233, P 7.5185639 ± 0.0000416 d, 231 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-118 b folded, Kepler](figures/Kepler-118_b_kepler_fold.svg)

## Kepler-118 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 66 | 66 | 1.94 | 0.07280 +0.00078 −0.00101 | 88.85 +0.11 −0.10 | 0.735 +0.027 −0.038 | 36.72 +1.91 −1.54 | 3.283 +0.037 −0.037 | 5300 +115 −145 | ok, 66 windows |

**All missions on one line:** 66 times over 3.9 yr; T0 2455700.401994 ± 0.000182, P 20.17202586 ± 8.7e-6 d; χ²ᵣ 1.191, scatter 2.308 min (median error 1.94 min). No flag.

No period stands out in the O − C.

Period change (not significant): 515.9 ± 1450 ms/yr (ΔBIC 4.038).

![O − C of Kepler-118 c](figures/Kepler-118_c_oc.svg)

![Kepler-118 c folded, Kepler](figures/Kepler-118_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-118 b, Kepler-118 c subtracted; 64,613 points over 1459.45 d, white noise 337.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.5392 d | 165.2 | 2.67 | 6.125 | 52 | candidate |
| 4.666413 d | 43.93 | 4.72 | 5.269 | 283 | candidate (one transit deviates (epoch 166, 9.0σ; another planet's transit or a gap's edge?)) |
| 2.686523 d | 50.06 | 2.15 | 5.12 | 494 | candidate |
| 4.918397 d | 46.84 | 3.94 | 4.937 | 270 | candidate |
| 2.051099 d | 53.6 | 1.15 | 4.895 | 209 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

