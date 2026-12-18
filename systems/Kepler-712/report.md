# Kepler-712

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007373451 | 26 | 29 min, 59 s | 669,786 | 2454965 to 2456424 |

## Kepler-712 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 62 | 58 | 10.5 | 0.03822 +0.00053 −0.00053 | 89.79 +0.14 −0.21 | 0.149 +0.142 −0.101 | 40.33 +0.63 −1.08 | 4.077 +0.041 −0.035 | 1461 +41 −40 | ok, 58 windows |

Kepler fit: Short cadence binned to 300 s in 21 windows (the model integrates over the longer exposure).

**All missions on one line:** 58 times over 3.9 yr; T0 2455692.373162 ± 0.000944, P 21.02251006 ± 5.2e-5 d; χ²ᵣ 1.296, scatter 13.25 min (median error 10.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4837 ± 8270 ms/yr (ΔBIC 3.617).

![O − C of Kepler-712 b](figures/Kepler-712_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.824 +0.183 −0.235 g/cm³, every a/R★ from it): Rp/R★ 0.03714 +0.00070 −0.00067, i 89.76 +0.15 −0.20°, b 0.167 +0.135 −0.108, a/R★ 40.41 +0.86 −1.15.

**Velocities:** no velocities.

![Kepler-712 b folded, Kepler](figures/Kepler-712_b_kepler_fold.svg)

## Kepler-712 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 7 | 7.92 | 0.05335 +0.00115 −0.00119 | 89.83 +0.02 −0.02 | 0.608 +0.051 −0.062 | 201.17 +10.27 −9.46 | 7.404 +0.140 −0.127 | 2847 +124 −125 | ok, 7 windows |

**All missions on one line:** 7 times over 3.7 yr; T0 2455721.031459 ± 0.002220, P 226.89072925 ± 1.1e-3 d; χ²ᵣ 1.12, scatter 7.929 min (median error 7.92 min). No flag.

![O − C of Kepler-712 c](figures/Kepler-712_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.824 +0.183 −0.235 g/cm³, every a/R★ from it): Rp/R★ 0.05383 +0.00090 −0.00084, i 89.82 +0.01 −0.01°, b 0.634 +0.032 −0.027, a/R★ 197.33 +4.19 −5.63.

**Velocities:** no velocities.

![Kepler-712 c folded, Kepler](figures/Kepler-712_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-712 b, Kepler-712 c subtracted; 668,093 points over 1459.45 d, white noise 558.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.83244 d | 382.3 | 3.37 | 6.217 | 14 | alias |
| 1.058323 d | 106.3 | 0.471 | 5.956 | 409 | alias |
| 9.516777 d | 229.3 | 0.863 | 5.81 | 47 | alias |
| 8.903019 d | 218.7 | 0.846 | 5.66 | 48 | candidate |
| 3.580145 d | 112.9 | 1.25 | 5.616 | 231 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

