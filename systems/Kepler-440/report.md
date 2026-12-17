# Kepler-440

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120495880 | 7 | 2 min, 3 min | 116,257 | 2459391 to 2460533 |
| Kepler | kplr006106282 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-440 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 9 | 25.1 | 0.02759 +0.00072 −0.00079 | 89.93 +0.05 −0.07 | 0.128 +0.121 −0.086 | 100.45 +2.80 −2.71 | 7.784 +0.200 −0.184 | 761 +40 −43 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 3.6 yr; T0 2455756.285127 ± 0.006550, P 101.11042070 ± 1.6e-3 d; χ²ᵣ 1.929, scatter 31.21 min (median error 25.1 min). No flag.

Period change (not significant): -487400 ± 281000 ms/yr (ΔBIC -3.615).

![O − C of Kepler-440 b](figures/Kepler-440_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-440 b folded, Kepler](figures/Kepler-440_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-440 b subtracted; 115,749 points over 1142.48 d, white noise 16930 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.7906 d | 29950 | 0.659 | 6.902 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 94.086 d | 21410 | 0.652 | 6.669 | 2 | unstable (single event: one transit carries 62% of the SNR²) |
| 39.89737 d | 12120 | 1.82 | 6.568 | 3 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 23, 3.7σ; another planet's transit or a gap's edge?)) |
| 97.2705 d | 16440 | 1.53 | 6.086 | 2 | unstable (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 9, 4.5σ; another planet's transit or a gap's edge?)) |
| 92.81963 d | 16860 | 1.01 | 6.084 | 2 | unstable (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-440 b subtracted; 49,973 points over 1426.41 d, white noise 381.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.2699 d | 318.7 | 2.13 | 5.88 | 15 | candidate |
| 64.70465 d | 276.6 | 3.14 | 5.779 | 14 | candidate |
| 22.21933 d | 217.6 | 1.42 | 5.773 | 44 | candidate |
| 62.35908 d | 245.6 | 2.63 | 5.748 | 19 | candidate |
| 45.11015 d | 256.2 | 1.87 | 5.478 | 24 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

