# Kepler-786

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138366498 | 4 | 2 min | 73,889 | 2459420 to 2460340 |
| Kepler | kplr003859079 | 23 | 29 min, 59 s | 639,026 | 2454965 to 2456391 |

## Kepler-786 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 19 | 12.8 | 0.03008 +0.00063 −0.00065 | 89.91 +0.06 −0.08 | 0.121 +0.104 −0.084 | 75.37 +1.60 −1.42 | 5.524 +0.101 −0.102 | 905 +39 −39 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 19 times over 3.8 yr; T0 2455569.685675 ± 0.002370, P 53.52895643 ± 3.3e-4 d; χ²ᵣ 1.437, scatter 14.8 min (median error 12.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): 17660 ± 60200 ms/yr (ΔBIC 2.821).

![O − C of Kepler-786 b](figures/Kepler-786_b_oc.svg)

**Velocities:** no velocities.

![Kepler-786 b folded, Kepler](figures/Kepler-786_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-786 b subtracted; 73,652 points over 919.53 d, white noise 23160 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 5.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.87695 d | 7579 | 1.47 | 6.243 | 11 | candidate |
| 49.83471 d | 12780 | 2.97 | 5.853 | 2 | unstable (single event: one transit carries 53% of the SNR²) |
| 45.54796 d | 13680 | 2.3 | 5.784 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 38.28733 d | 9642 | 3.81 | 5.658 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 31.53074 d | 9635 | 3.81 | 5.654 | 2 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-786 b subtracted; 637,376 points over 1426.42 d, white noise 423.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.49312 d | 333.4 | 1.46 | 6.755 | 25 | alias |
| 17.62325 d | 174.1 | 2.04 | 6.339 | 63 | candidate |
| 3.266979 d | 120.7 | 0.775 | 6.171 | 132 | candidate |
| 19.91003 d | 262.5 | 0.964 | 6.065 | 21 | alias |
| 10.67161 d | 148.5 | 1.72 | 6.053 | 92 | alias (one transit deviates (epoch 90, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

