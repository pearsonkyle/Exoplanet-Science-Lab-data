# Kepler-991

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28084836 | 4 | 2 min | 67,585 | 2460368 to 2460584 |
| Kepler | kplr011622600 | 16 | 29 min, 59 s | 66,127 | 2454965 to 2456424 |

## Kepler-991 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.66) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 14 | 8.16 | 0.04112 +0.00091 −0.00105 | 89.68 +0.04 −0.04 | 0.602 +0.045 −0.052 | 107.15 +4.27 −3.64 | 4.989 +0.101 −0.106 | 1691 +76 −85 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.66; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 3.4 yr; T0 2455619.867478 ± 0.002100, P 82.53429168 ± 4.7e-4 d; χ²ᵣ 1.829, scatter 10.81 min (median error 8.16 min). No flag.

No period stands out in the O − C.

Period change (not significant): 65010 ± 79000 ms/yr (ΔBIC 1.401).

![O − C of Kepler-991 b](figures/Kepler-991_b_oc.svg)

**Velocities:** no velocities.

![Kepler-991 b folded, Kepler](figures/Kepler-991_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-991 b subtracted; 67,261 points over 216.641 d, white noise 23840 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.608518 d | 9074 | 0.686 | 5.872 | 13 | candidate |
| 9.080372 d | 9016 | 0.824 | 5.799 | 11 | candidate |
| 18.14581 d | 11180 | 1.08 | 5.573 | 5 | candidate |
| 4.087818 d | 7576 | 0.514 | 5.493 | 22 | candidate |
| 49.59765 d | 8660 | 2.74 | 5.265 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-991 b subtracted; 65,849 points over 1459.46 d, white noise 425.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.16934 d | 259.1 | 1.4 | 5.8 | 34 | candidate |
| 10.66276 d | 186.1 | 0.943 | 5.732 | 0 |  (0 transits with data) |
| 59.8621 d | 374.8 | 1.26 | 5.656 | 11 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 18, 6.1σ; another planet's transit or a gap's edge?)) |
| 32.03695 d | 268.1 | 1.26 | 5.644 | 22 | alias |
| 11.28993 d | 164.7 | 1.13 | 5.428 | 31 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

