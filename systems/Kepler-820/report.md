# Kepler-820

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122685803 | 7 | 30 min, 10 min, 3 min | 36,154 | 2458683 to 2460559 |
| Kepler | kplr004155328 | 16 | 29 min, 59 s | 104,165 | 2454965 to 2456424 |

## Kepler-820 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 10 | 4.85 | 0.04299 +0.00058 −0.00047 | 89.37 +0.05 −0.07 | 0.717 +0.035 −0.032 | 65.59 +2.93 −3.36 | 11.274 +0.110 −0.095 | 1848 +50 −40 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.5 yr; T0 2455765.585509 ± 0.001630, P 127.83373271 ± 5.1e-4 d; χ²ᵣ 2.257, scatter 6.575 min (median error 4.85 min). No flag.

No period stands out in the O − C.

Period change (not significant): -18110 ± 91200 ms/yr (ΔBIC 2.214).

![O − C of Kepler-820 b](figures/Kepler-820_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-820 b folded, Kepler](figures/Kepler-820_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-820 b subtracted; 35,797 points over 1875.84 d, white noise 197700 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.80378 d | 755700 | 2.44 | 16.37 | 3 | candidate |
| 45.52923 d | 562900 | 1.9 | 14.75 | 2 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 24, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ) |
| 97.20859 d | 723200 | 2.44 | 14.71 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 48.60429 d | 723200 | 2.44 | 14.71 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 43.20411 d | 713800 | 2.44 | 14.64 | 2 | alias (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-820 b subtracted; 103,871 points over 1459.45 d, white noise 192.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.01118 d | 124.5 | 2.58 | 5.895 | 35 | candidate |
| 98.65545 d | 206.7 | 2.9 | 5.706 | 11 | candidate |
| 25.17956 d | 160.7 | 0.854 | 5.676 | 1 |  (1 transit with data) |
| 11.67495 d | 49.61 | 5.3 | 5.548 | 111 | candidate |
| 75.52914 d | 169.7 | 2.4 | 5.528 | 18 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 10, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

