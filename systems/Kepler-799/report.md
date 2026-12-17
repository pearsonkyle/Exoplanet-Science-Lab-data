# Kepler-799

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158419284 | 2 | 2 min | 34,724 | 2460507 to 2460559 |
| Kepler | kplr008678594 | 18 | 29 min, 59 s | 163,736 | 2454965 to 2456424 |

## Kepler-799 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 9 | 3.05 | 0.06472 +0.00062 −0.00047 | 89.91 +0.06 −0.09 | 0.151 +0.133 −0.104 | 94.11 +1.08 −2.62 | 11.413 +0.062 −0.059 | 4189 +81 −61 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 3.7 yr; T0 2455582.887494 ± 0.001250, P 133.46109481 ± 4.4e-4 d; χ²ᵣ 3.001, scatter 5.886 min (median error 3.05 min). No flag.

Period change (not significant): -18010 ± 64600 ms/yr (ΔBIC 1.964).

![O − C of Kepler-799 b](figures/Kepler-799_b_oc.svg)

**Velocities:** no velocities.

![Kepler-799 b folded, Kepler](figures/Kepler-799_b_kepler_fold.svg)

## Kepler-799 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 15.7) | — | 0.01858 +0.00075 −0.00081 | 88.48 +0.30 −0.29 | 0.740 +0.058 −0.081 | 27.92 +3.01 −2.80 | 2.905 +0.114 −0.091 | 345 +29 −29 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455689.86347 ± 0.00248, P 15.1941866 ± 0.0000896 d, 296 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-799 c folded, Kepler](figures/Kepler-799_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-799 b, Kepler-799 c subtracted; 34,556 points over 52.6508 d, white noise 26880 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.32569 d | 13620 | 1.1 | 5.031 | 4 | candidate |
| 1.936689 d | 7559 | 0.56 | 4.94 | 24 | candidate |
| 2.857972 d | 6683 | 0.929 | 4.863 | 18 | candidate |
| 7.208372 d | 13670 | 0.485 | 4.798 | 8 | candidate |
| 7.779997 d | 13240 | 1 | 4.731 | 4 | alias (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-799 b, Kepler-799 c subtracted; 163,207 points over 1459.45 d, white noise 365.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.96299 d | 290.2 | 3.27 | 6.522 | 12 | candidate |
| 73.51792 d | 280.8 | 2.61 | 6.521 | 18 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 7.6σ; another planet's transit or a gap's edge?)) |
| 27.70632 d | 165.8 | 2.82 | 6.387 | 44 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 1, 8.3σ; another planet's transit or a gap's edge?)) |
| 8.039705 d | 119.9 | 1.36 | 5.96 | 117 | alias |
| 3.605872 d | 134.7 | 0.452 | 5.824 | 21 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

