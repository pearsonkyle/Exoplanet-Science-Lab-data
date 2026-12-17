# Kepler-590

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010873260 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-590 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 182 | 179 | 7.22 | 0.03200 +0.00045 −0.00047 | 86.75 +0.68 −0.72 | 0.496 +0.077 −0.085 | 8.75 +0.42 −0.49 | 4.642 +0.037 −0.034 | 1024 +29 −30 | ok, 179 windows |

**All missions on one line:** 179 times over 4.0 yr; T0 2455659.714104 ± 0.000394, P 5.85297042 ± 5.6e-6 d; χ²ᵣ 1.157, scatter 8.483 min (median error 7.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): -837.6 ± 953 ms/yr (ΔBIC 4.294).

![O − C of Kepler-590 b](figures/Kepler-590_b_oc.svg)

**Velocities:** no velocities.

![Kepler-590 b folded, Kepler](figures/Kepler-590_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-590 b subtracted; 51,561 points over 1459.45 d, white noise 252.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.10296 d | 131.4 | 0.66 | 5.272 | 0 |  (0 transits with data) |
| 6.267517 d | 104.1 | 0.435 | 4.463 | 0 |  (0 transits with data) |
| 6.140182 d | 57.61 | 1.34 | 4.46 | 118 | unstable |
| 20.25455 d | 92.86 | 1.69 | 4.369 | 51 | alias |
| 4.35705 d | 58.47 | 0.898 | 4.35 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

