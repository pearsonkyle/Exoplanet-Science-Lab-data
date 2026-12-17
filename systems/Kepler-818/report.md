# Kepler-818

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184417625 | 4 | 2 min | 72,827 | 2460313 to 2460559 |
| Kepler | kplr004282872 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-818 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.83) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | 108 | 4.38 | 0.04901 +0.00082 −0.00077 | 89.07 +0.52 −0.38 | 0.358 +0.117 −0.193 | 21.94 +1.14 −1.20 | 3.450 +0.031 −0.031 | 2402 +81 −75 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.83; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 108 times over 3.9 yr; T0 2455693.018822 ± 0.000304, P 10.03538506 ± 7.0e-6 d; χ²ᵣ 1.081, scatter 4.998 min (median error 4.38 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1753 ± 1180 ms/yr (ΔBIC 2.313).

![O − C of Kepler-818 b](figures/Kepler-818_b_oc.svg)

**Velocities:** no velocities.

![Kepler-818 b folded, Kepler](figures/Kepler-818_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-818 b subtracted; 72,501 points over 246.345 d, white noise 46900 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.98379 d | 47250 | 1.52 | 7.953 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 46.48785 d | 46880 | 1.52 | 7.887 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 53.82379 d | 47810 | 1.18 | 6.904 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 22.082 d | 23620 | 1.41 | 6.103 | 5 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 10, 4.4σ; another planet's transit or a gap's edge?)) |
| 15.8966 d | 23410 | 1.55 | 5.596 | 5 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-818 b subtracted; 51,657 points over 1459.45 d, white noise 420.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.14127 d | 326.7 | 0.737 | 6.341 | 0 |  (0 transits with data) |
| 7.868923 d | 219.5 | 0.603 | 5.907 | 0 |  (0 transits with data) |
| 4.191682 d | 135.4 | 0.748 | 5.585 | 0 |  (0 transits with data) |
| 17.54372 d | 223.4 | 1.11 | 5.556 | 11 | candidate |
| 3.257513 d | 132.3 | 0.583 | 5.475 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

