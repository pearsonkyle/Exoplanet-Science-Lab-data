# Kepler-596

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416267321 | 13 | 2 min | 200,672 | 2459391 to 2460584 |
| Kepler | kplr012600735 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-596 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | 59 | 10.5 | 0.02592 +0.00041 −0.00038 | 88.46 +0.16 −0.18 | 0.740 +0.037 −0.037 | 27.47 +1.52 −1.67 | 4.207 +0.061 −0.054 | 672 +21 −19 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 59 times over 3.9 yr; T0 2455725.612978 ± 0.000946, P 21.30019280 ± 4.7e-5 d; χ²ᵣ 1.075, scatter 11.89 min (median error 10.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 21010 ± 8020 ms/yr (ΔBIC -3.298).

![O − C of Kepler-596 b](figures/Kepler-596_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-596 b folded, Kepler](figures/Kepler-596_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-596 b subtracted; 199,581 points over 1193.68 d, white noise 10710 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.40837 d | 5894 | 7.56 | 7.599 | 3 | candidate (single event: one transit carries 78% of the SNR²) |
| 96.22061 d | 12950 | 6.73 | 7.13 | 1 |  (1 transit with data) |
| 70.6848 d | 4038 | 5.96 | 6.094 | 3 | alias (single event: one transit carries 93% of the SNR²) |
| 82.14136 d | 5098 | 2.4 | 5.825 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 5, -4.1σ; another planet's transit or a gap's edge?)) |
| 54.58851 d | 6345 | 1.27 | 5.415 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 16, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-596 b subtracted; 64,576 points over 1459.45 d, white noise 225.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.079933 d | 46.69 | 2.63 | 6.255 | 219 | candidate |
| 12.15985 d | 49.44 | 3.97 | 5.816 | 112 | alias |
| 25.35705 d | 87.15 | 2.6 | 5.625 | 52 | candidate |
| 15.10691 d | 113.7 | 0.897 | 5.612 | 0 |  (0 transits with data) |
| 3.473925 d | 57.62 | 0.726 | 5.296 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

