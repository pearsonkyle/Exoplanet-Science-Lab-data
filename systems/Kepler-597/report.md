# Kepler-597

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138214174 | 4 | 2 min | 74,712 | 2459391 to 2459824 |
| Kepler | kplr004165473 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-597 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | 65 | 11.5 | 0.02340 +0.00042 −0.00043 | 89.40 +0.36 −0.30 | 0.260 +0.114 −0.152 | 24.69 +0.69 −0.86 | 3.982 +0.062 −0.060 | 548 +20 −20 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 65 times over 3.9 yr; T0 2455636.658686 ± 0.001420, P 13.02367285 ± 4.5e-5 d; χ²ᵣ 2.266, scatter 21.6 min (median error 11.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 4412 ± 8130 ms/yr (ΔBIC 3.507).

![O − C of Kepler-597 b](figures/Kepler-597_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-597 b folded, Kepler](figures/Kepler-597_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-597 b subtracted; 74,515 points over 433.571 d, white noise 16330 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.916199 d | 3874 | 1.45 | 6.051 | 19 | candidate |
| 3.61729 d | 2919 | 1.58 | 5.861 | 29 | candidate |
| 0.6570882 d | 1453 | 1.12 | 5.775 | 159 | alias |
| 1.313026 d | 1819 | 1.39 | 5.726 | 81 | alias |
| 9.042974 d | 7306 | 0.512 | 5.594 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-597 b subtracted; 51,621 points over 1459.45 d, white noise 198.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.52373 d | 100.7 | 1.47 | 6.841 | 83 | unstable |
| 65.12063 d | 82.27 | 9.35 | 6.293 | 15 | residue (inconsistent depths: χ²/dof 4.2) |
| 10.89406 d | 90.49 | 1.24 | 6.039 | 47 | candidate |
| 4.174614 d | 50.74 | 1.53 | 6.033 | 242 | candidate |
| 10.24367 d | 59.17 | 2.43 | 5.796 | 106 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

