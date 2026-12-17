# Kepler-450

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27534138 | 13 | 30 min, 2 min, 3 min | 188,016 | 2458683 to 2460584 |
| Kepler | kplr012314973 | 39 | 29 min, 59 s | 1,453,733 | 2454954 to 2456424 |

## Kepler-450 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 16.4) | — | 0.03097 +0.00109 −0.00113 | 89.06 +0.49 −0.37 | 0.422 +0.132 −0.210 | 25.88 +1.64 −1.82 | 7.890 +0.240 −0.233 | 959 +68 −68 | ok, 10 windows |
| Kepler | 40 | 39 | 1.35 | 0.03460 +0.00022 −0.00013 | 89.64 +0.26 −0.27 | 0.175 +0.122 −0.125 | 27.49 +0.37 −0.80 | 8.070 +0.015 −0.014 | 1197 +15 −9 | ok, 39 windows |

TESS: too shallow to time transit by transit; all 16 transits folded at one period: T0 2459647.87196 ± 0.00648, P 28.4551448 ± 0.000336 d, 892 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 35 windows (the model integrates over the longer exposure).

**All missions on one line:** 39 times over 3.9 yr; T0 2455834.898525 ± 0.000322, P 28.45488446 ± 2.6e-5 d; χ²ᵣ 4.49, scatter 3.145 min (median error 1.35 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1360 ± 4320 ms/yr (ΔBIC 3.219).

![O − C of Kepler-450 b](figures/Kepler-450_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 42 times over 14.72 yr (Kepler 39, TESS 3): dP/dt 2581 ± 1150 ms/yr (ΔBIC -1.337). No flag.

![All published times of Kepler-450 b](figures/Kepler-450_b_baseline.svg)

![Kepler-450 b folded, TESS](figures/Kepler-450_b_tess_fold.svg)

![Kepler-450 b folded, Kepler](figures/Kepler-450_b_kepler_fold.svg)

## Kepler-450 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | 59 | 9.46 | 0.01547 +0.00030 −0.00025 | 88.86 +0.73 −0.58 | 0.337 +0.140 −0.207 | 17.05 +0.87 −1.10 | 6.620 +0.055 −0.052 | 239 +9 −8 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

Kepler fit: 20 of 59 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 59 times over 4.0 yr; T0 2455802.250819 ± 0.001160, P 15.41317887 ± 4.7e-5 d; χ²ᵣ 2.247, scatter 19.79 min (median error 9.46 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6079 ± 7410 ms/yr (ΔBIC 2.567).

![O − C of Kepler-450 c](figures/Kepler-450_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-450 c folded, Kepler](figures/Kepler-450_c_kepler_fold.svg)

## Kepler-450 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 4.18) | — | — | — | — | — | — | — | not run |
| Kepler | 153 | not recovered (fold SNR 6.8) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.8; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-450 b, Kepler-450 c, Kepler-450 d subtracted; 187,097 points over 1900.95 d, white noise 2046 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.286988 d | 326.8 | 1.41 | 6.025 | 47 | candidate |
| 5.784411 d | 224 | 2.48 | 5.783 | 55 | candidate |
| 11.56813 d | 363.2 | 1.73 | 5.71 | 29 | residue |
| 59.14024 d | 511.9 | 4.4 | 5.495 | 5 | alias |
| 68.64696 d | 713.7 | 3.15 | 5.476 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-450 b, Kepler-450 c, Kepler-450 d subtracted; 1,448,531 points over 1470.43 d, white noise 308.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.94606 d | 67.65 | 13.2 | 6.708 | 15 | candidate |
| 4.794855 d | 17.22 | 10.5 | 6.396 | 248 | alias (one transit deviates (epoch 272, 5.1σ; another planet's transit or a gap's edge?)) |
| 1.5914 d | 9.721 | 10.8 | 6.39 | 751 | alias (inconsistent depths: χ²/dof 1.2) |
| 8.368307 d | 18.19 | 14.5 | 6.066 | 146 | alias (one transit deviates (epoch 132, 3.8σ; another planet's transit or a gap's edge?)) |
| 4.684808 d | 12.38 | 17.3 | 5.949 | 257 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

