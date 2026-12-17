# Kepler-201

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138297190 | 9 | 30 min, 10 min, 2 min | 88,718 | 2458683 to 2460559 |
| Kepler | kplr005966154 | 18 | 29 min, 59 s | 185,871 | 2454954 to 2456424 |

## Kepler-201 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | 42 | 8.81 | 0.01829 +0.00025 −0.00027 | 89.09 +0.16 −0.15 | 0.486 +0.058 −0.072 | 30.70 +1.18 −1.16 | 5.712 +0.075 −0.067 | 334 +9 −10 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 42 times over 3.9 yr; T0 2455692.573243 ± 0.000855, P 25.67215393 ± 5.0e-5 d; χ²ᵣ 0.8335, scatter 8.068 min (median error 8.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4965 ± 9320 ms/yr (ΔBIC 3.454).

![O − C of Kepler-201 b](figures/Kepler-201_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-201 b folded, Kepler](figures/Kepler-201_b_kepler_fold.svg)

## Kepler-201 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | 7 | 13.1 | 0.01706 +0.00032 −0.00036 | 89.92 +0.06 −0.07 | 0.139 +0.117 −0.098 | 98.16 +1.78 −2.16 | 11.865 +0.165 −0.185 | 291 +11 −12 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.7 yr; T0 2455768.838886 ± 0.003480, P 151.88520558 ± 1.0e-3 d; χ²ᵣ 1.008, scatter 11.64 min (median error 13.1 min). No flag.

![O − C of Kepler-201 c](figures/Kepler-201_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-201 c folded, Kepler](figures/Kepler-201_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-201 b, Kepler-201 c subtracted; 88,294 points over 1875.84 d, white noise 3369 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.56383 d | 6432 | 2.1 | 8.733 | 2 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 13, 5.0σ; another planet's transit or a gap's edge?)) |
| 84.97901 d | 4500 | 2.5 | 8.405 | 3 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 13, 4.0σ; another planet's transit or a gap's edge?)) |
| 91.54095 d | 4164 | 3.22 | 7.081 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 8.863561 d | 2065 | 0.507 | 6.286 | 25 | candidate |
| 11.96627 d | 1519 | 1.15 | 5.607 | 15 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-201 b, Kepler-201 c subtracted; 184,892 points over 1470.42 d, white noise 102.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.4276 d | 46.11 | 1.36 | 6.544 | 76 | alias |
| 6.213782 d | 32.8 | 1.1 | 5.888 | 51 | alias (odd/even depths differ by 3.0σ; odd/even depths differ by 3.1σ (16 and 50 ppm): an eclipsing binary at 12.4276 d?) |
| 8.922531 d | 36.68 | 1.22 | 5.714 | 64 | candidate |
| 10.13941 d | 34.25 | 1.56 | 5.664 | 110 | alias |
| 6.329886 d | 24.23 | 1.58 | 5.168 | 182 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

