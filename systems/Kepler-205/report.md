# Kepler-205

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399822422 | 9 | 30 min, 2 min | 125,711 | 2458683 to 2460533 |
| Kepler | kplr006425957 | 27 | 29 min, 59 s | 874,818 | 2454954 to 2456391 |

## Kepler-205 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 83 | not recovered (fold SNR 6.89) | — | — | — | — | — | — | — | not run |
| Kepler | 347 | folded (SNR 84) | — | 0.02101 +0.00040 −0.00039 | 88.66 +0.73 −0.60 | 0.264 +0.107 −0.142 | 11.35 +0.31 −0.38 | 1.829 +0.021 −0.021 | 441 +17 −16 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 376 transits folded at one period: T0 2455673.46536 ± 0.0016, P 2.7556381 ± 0.0000106 d, 462 ppm in the fold.

Kepler fit: 71 of 213 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-205 b folded, Kepler](figures/Kepler-205_b_kepler_fold.svg)

## Kepler-205 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.88) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 48 | 5.91 | 0.02552 +0.00039 −0.00035 | 89.10 +0.07 −0.07 | 0.668 +0.030 −0.035 | 42.36 +1.54 −1.37 | 2.849 +0.040 −0.036 | 651 +20 −18 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.88; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**All missions on one line:** 48 times over 3.9 yr; T0 2455777.306202 ± 0.000713, P 20.30654783 ± 3.4e-5 d; χ²ᵣ 2.033, scatter 8.566 min (median error 5.91 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1478 ± 5520 ms/yr (ΔBIC 3.725).

![O − C of Kepler-205 c](figures/Kepler-205_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-205 c folded, Kepler](figures/Kepler-205_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-205 b, Kepler-205 c subtracted; 125,191 points over 1849.77 d, white noise 5020 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.16863 d | 3612 | 1.91 | 6.411 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 68.15251 d | 3669 | 2.25 | 6.201 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 93.94349 d | 2943 | 3.44 | 6.185 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 34.07736 d | 2253 | 2.06 | 5.88 | 5 | alias (single event: one transit carries 53% of the SNR²) |
| 49.29593 d | 2210 | 2.07 | 5.859 | 5 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-205 b, Kepler-205 c subtracted; 872,590 points over 1437.39 d, white noise 692.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.21318 d | 133.7 | 3.07 | 6.098 | 12 | alias (one transit deviates (epoch 15, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (244 and 46 ppm): an eclipsing binary at 170.4264 d?) |
| 89.76358 d | 249.8 | 0.854 | 5.99 | 9 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 6, 4.9σ; another planet's transit or a gap's edge?)) |
| 76.4613 d | 141.8 | 2.31 | 5.754 | 12 | alias |
| 42.71028 d | 138.3 | 1.25 | 5.446 | 17 | candidate |
| 95.02824 d | 102.9 | 3.9 | 4.833 | 9 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

