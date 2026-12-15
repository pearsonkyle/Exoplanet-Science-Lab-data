# Kepler-1535

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003732035 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1535 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 9 | 18.3 | 0.02124 +0.00052 −0.00050 | 89.88 +0.09 −0.10 | 0.209 +0.154 −0.149 | 99.21 +3.20 −4.09 | 10.636 +0.225 −0.237 | 451 +22 −21 | ok, 9 windows |

**All missions on one line:** 9 times over 3.8 yr; T0 2455542.695434 ± 0.009600, P 138.95002081 ± 4.1e-3 d; χ²ᵣ 6.108, scatter 42.68 min (median error 18.3 min). Flags: excess scatter.

Period change (not significant): 452200 ± 577000 ms/yr (ΔBIC -1.549).

![O − C of Kepler-1535 b](figures/Kepler-1535_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1535 b folded, Kepler](figures/Kepler-1535_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1535 b subtracted; 64,564 points over 1459.45 d, white noise 229.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.951809 d | 77.42 | 0.456 | 6.123 | 0 |  (0 transits with data) |
| 9.753989 d | 71.93 | 1.52 | 5.688 | 134 | candidate |
| 45.9809 d | 88.49 | 4.15 | 5.246 | 28 | alias |
| 9.562583 d | 40.26 | 3.89 | 5.141 | 141 | candidate |
| 4.522743 d | 40.68 | 1.77 | 5.087 | 292 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

