# Kepler-685

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138364831 | 8 | 2 min | 148,034 | 2459391 to 2460559 |
| Kepler | kplr003351888 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-685 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 130 | folded (SNR 19.6) | — | 0.09227 +0.00361 −0.00308 | 85.17 +3.26 −3.27 | 0.431 +0.197 −0.278 | 5.10 +0.46 −0.65 | 2.468 +0.099 −0.082 | 8514 +678 −559 | ok, 130 windows |
| Kepler | 660 | 660 | 1.51 | 0.08133 +0.00125 −0.00054 | 87.00 +1.66 −1.45 | 0.285 +0.120 −0.153 | 5.42 +0.20 −0.20 | 2.409 +0.008 −0.023 | 6614 +205 −87 | ok, not converged, 660 windows |

TESS: too shallow to time transit by transit; all 137 transits folded at one period: T0 2459974.67157 ± 0.00202, P 1.6255199 ± 0.00000974 d, 8280 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 660 times over 4.0 yr; T0 2455668.665207 ± 0.000043, P 1.62552221 ± 1.6e-7 d; χ²ᵣ 1.131, scatter 1.736 min (median error 1.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 27 ± 26.4 ms/yr (ΔBIC 5.313).

![O − C of Kepler-685 b](figures/Kepler-685_b_oc.svg)

**Velocities:** no velocities.

![Kepler-685 b folded, TESS](figures/Kepler-685_b_tess_fold.svg)

![Kepler-685 b folded, Kepler](figures/Kepler-685_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-685 b subtracted; 147,493 points over 1168.55 d, white noise 31180 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.71891 d | 14050 | 2.79 | 7.072 | 4 | candidate |
| 67.87586 d | 16550 | 2.79 | 6.833 | 3 | candidate |
| 83.63429 d | 14520 | 5 | 6.756 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 86.26903 d | 11390 | 4.6 | 6.578 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 21.4262 d | 6652 | 3.65 | 5.926 | 9 | candidate (one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-685 b subtracted; 51,712 points over 1459.45 d, white noise 425.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.81077 d | 267.2 | 6.01 | 6.342 | 10 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 5, 5.6σ; another planet's transit or a gap's edge?)) |
| 1.192979 d | 70.97 | 0.697 | 5.185 | 0 |  (0 transits with data) |
| 0.5487327 d | 56.93 | 0.45 | 4.944 | 0 |  (0 transits with data) |
| 0.9411636 d | 63.52 | 0.502 | 4.411 | 0 |  (0 transits with data) |
| 1.212701 d | 60.04 | 0.704 | 4.386 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

