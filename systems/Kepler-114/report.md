# Kepler-114

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010925104 | 43 | 29 min, 59 s | 1,748,265 | 2454965 to 2456391 |

## Kepler-114 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 237 | folded (SNR 42.1) | — | 0.01648 +0.00040 −0.00039 | 89.51 +0.32 −0.51 | 0.144 +0.142 −0.095 | 16.72 +0.43 −0.49 | 2.370 +0.054 −0.048 | 272 +13 −13 | ok, 79 windows |

Kepler: too shallow to time transit by transit; all 255 transits folded at one period: T0 2455678.81888 ± 0.00211, P 5.1885619 ± 0.0000266 d, 270 ppm in the fold.

Kepler fit: 79 of 237 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-114 b folded, Kepler](figures/Kepler-114_b_kepler_fold.svg)

## Kepler-114 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 151 | 124 | 7.41 | 0.02218 +0.00039 −0.00037 | 89.50 +0.33 −0.40 | 0.204 +0.146 −0.134 | 23.04 +0.48 −0.90 | 2.667 +0.030 −0.033 | 492 +18 −16 | ok, 62 windows |

Kepler fit: 62 of 124 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 124 times over 3.9 yr; T0 2455764.090388 ± 0.000498, P 8.04133685 ± 1.1e-5 d; χ²ᵣ 1.386, scatter 10.74 min (median error 7.41 min). No flag.

No period stands out in the O − C.

Period change (not significant): -878.6 ± 1910 ms/yr (ΔBIC 4.528).

![O − C of Kepler-114 c](figures/Kepler-114_c_oc.svg)

![Kepler-114 c folded, Kepler](figures/Kepler-114_c_kepler_fold.svg)

## Kepler-114 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 106 | 106 | 2.46 | 0.03522 +0.00055 −0.00070 | 89.00 +0.26 −0.20 | 0.493 +0.072 −0.105 | 28.25 +1.58 −1.39 | 2.899 +0.015 −0.014 | 1241 +39 −49 | ok, 106 windows |

Kepler fit: Short cadence binned to 300 s in 104 windows (the model integrates over the longer exposure).

**All missions on one line:** 106 times over 3.9 yr; T0 2455741.154301 ± 0.000260, P 11.77614168 ± 8.3e-6 d; χ²ᵣ 2.522, scatter 4.408 min (median error 2.46 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 164.39 d, half-amplitude 3.177 ± 0.332 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 7.68e-8.

![O − C of Kepler-114 d](figures/Kepler-114_d_oc.svg)

![Kepler-114 d folded, Kepler](figures/Kepler-114_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-114 b, Kepler-114 c, Kepler-114 d subtracted; 1,743,751 points over 1426.42 d, white noise 836.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.68028 d | 103.6 | 3.87 | 7.18 | 26 | threshold |
| 94.20039 d | 121.4 | 4.76 | 6.857 | 13 | candidate |
| 8.443244 d | 55.32 | 1.95 | 6.156 | 148 | alias |
| 10.33616 d | 34.32 | 4.8 | 5.901 | 119 | alias (one transit deviates (epoch 61, 5.0σ; another planet's transit or a gap's edge?)) |
| 4.624936 d | 33.35 | 2.39 | 5.573 | 265 | alias (one transit deviates (epoch 226, 7.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

