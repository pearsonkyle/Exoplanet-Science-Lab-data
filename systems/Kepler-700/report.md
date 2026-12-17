# Kepler-700

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006191521 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-700 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 17 | 17 | 4.19 | 0.05489 +0.00083 −0.00077 | 89.63 +0.21 −0.14 | 0.360 +0.107 −0.193 | 55.81 +3.06 −2.90 | 10.985 +0.085 −0.081 | 3013 +92 −84 | ok, 17 windows |

**All missions on one line:** 17 times over 3.8 yr; T0 2455683.873587 ± 0.000973, P 80.87232794 ± 2.0e-4 d; χ²ᵣ 1.818, scatter 5.683 min (median error 4.19 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2901 ± 31100 ms/yr (ΔBIC 2.817).

![O − C of Kepler-700 b](figures/Kepler-700_b_oc.svg)

**Velocities:** no velocities.

![Kepler-700 b folded, Kepler](figures/Kepler-700_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-700 b subtracted; 64,584 points over 1459.45 d, white noise 352.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.16279 d | 296.3 | 2.16 | 5.861 | 15 | unstable |
| 78.36383 d | 269 | 2.06 | 5.722 | 17 | residue |
| 63.51565 d | 270.9 | 1.61 | 5.634 | 21 | candidate |
| 65.80194 d | 202.5 | 3.03 | 5.542 | 19 | candidate (odd/even depths differ by 3.0σ) |
| 57.53754 d | 187.5 | 2.66 | 5.369 | 24 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

