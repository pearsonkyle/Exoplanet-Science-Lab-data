# Kepler-857

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271158887 | 2 | 2 min | 36,358 | 2460507 to 2460559 |
| Kepler | kplr007761545 | 16 | 29 min, 59 s | 66,127 | 2454965 to 2456424 |

## Kepler-857 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 2.64 | 0.06453 +0.00065 −0.00075 | 89.64 +0.05 −0.05 | 0.549 +0.048 −0.064 | 86.60 +3.69 −3.28 | 6.864 +0.055 −0.044 | 4164 +84 −96 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.5 yr; T0 2455676.819421 ± 0.000680, P 85.35155262 ± 1.5e-4 d; χ²ᵣ 2.398, scatter 5.507 min (median error 2.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): -16530 ± 25900 ms/yr (ΔBIC 1.795).

![O − C of Kepler-857 b](figures/Kepler-857_b_oc.svg)

**Velocities:** no velocities.

![Kepler-857 b folded, Kepler](figures/Kepler-857_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-857 b subtracted; 36,189 points over 52.6539 d, white noise 24980 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.812426 d | 13660 | 0.265 | 5.842 | 19 | candidate |
| 18.34409 d | 13720 | 1.4 | 5.472 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 23.00352 d | 16240 | 1.39 | 5.296 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 15.8157 d | 13830 | 1.23 | 5.163 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 0.7562797 d | 4018 | 0.653 | 5.124 | 66 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-857 b subtracted; 65,871 points over 1459.46 d, white noise 342 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.25362 d | 195.5 | 4.58 | 5.778 | 14 | unstable (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 1, 4.9σ; another planet's transit or a gap's edge?)) |
| 4.596892 d | 119.1 | 0.638 | 5.728 | 0 |  (0 transits with data) |
| 15.23724 d | 111.4 | 2.24 | 5.451 | 79 | candidate |
| 46.02353 d | 173.4 | 2.68 | 5.446 | 27 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 24, 7.7σ; another planet's transit or a gap's edge?)) |
| 4.766424 d | 138.2 | 0.452 | 5.441 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

