# Kepler-1774

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121660779 | 9 | 30 min, 10 min, 2 min | 85,570 | 2458683 to 2460533 |
| Kepler | kplr005695524 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1774 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | 20 | 10.6 | 0.02424 +0.00062 −0.00051 | 89.19 +0.07 −0.07 | 0.831 +0.022 −0.027 | 59.07 +3.60 −3.49 | 4.637 +0.111 −0.101 | 588 +30 −25 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.8 yr; T0 2455639.453208 ± 0.002220, P 59.77098907 ± 3.1e-4 d; χ²ᵣ 2.036, scatter 13.51 min (median error 10.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): -81360 ± 53700 ms/yr (ΔBIC -1.675).

![O − C of Kepler-1774 b](figures/Kepler-1774_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1774 b folded, Kepler](figures/Kepler-1774_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1774 b subtracted; 85,105 points over 1849.77 d, white noise 8897 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.05658 d | 4181 | 11.3 | 7.47 | 2 | candidate (single event: one transit carries 90% of the SNR²) |
| 95.82545 d | 4599 | 7.44 | 7.447 | 3 | alias (single event: one transit carries 57% of the SNR²) |
| 29.55469 d | 4937 | 4.47 | 7.355 | 6 | candidate (single event: one transit carries 57% of the SNR²) |
| 68.62906 d | 4116 | 11.3 | 7.135 | 3 | alias (single event: one transit carries 95% of the SNR²) |
| 49.21407 d | 3230 | 12.2 | 7.04 | 3 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 22, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (4938 and 1607 ppm): an eclipsing binary at 98.4281 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1774 b subtracted; 64,551 points over 1459.45 d, white noise 162.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.93772 d | 60.17 | 3.81 | 5.645 | 39 | candidate |
| 8.71424 d | 63.56 | 0.863 | 5.555 | 0 |  (0 transits with data) |
| 1.926861 d | 36.83 | 0.568 | 5.509 | 0 |  (0 transits with data) |
| 3.141074 d | 42.66 | 0.666 | 5.482 | 0 |  (0 transits with data) |
| 5.620489 d | 28.26 | 2.54 | 5.233 | 231 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

