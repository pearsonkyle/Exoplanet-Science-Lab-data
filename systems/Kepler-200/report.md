# Kepler-200

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120252452 | 8 | 30 min, 2 min | 123,597 | 2458683 to 2460533 |
| Kepler | kplr005941160 | 13 | 29 min, 59 s | 170,771 | 2454965 to 2456391 |

## Kepler-200 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 30.1) | — | 0.01603 +0.00044 −0.00045 | 88.70 +0.43 −0.36 | 0.425 +0.092 −0.132 | 18.60 +0.88 −0.85 | 3.247 +0.089 −0.073 | 257 +14 −14 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 112 transits folded at one period: T0 2455675.02159 ± 0.00283, P 8.5948212 ± 0.000059 d, 260 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-200 b folded, Kepler](figures/Kepler-200_b_kepler_fold.svg)

## Kepler-200 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 12.3) | — | 0.01534 +0.01312 −0.00356 | 87.39 +0.25 −0.35 | 0.933 +0.089 −0.060 | 20.68 +0.90 −0.81 | 1.517 +0.413 −0.774 | 235 +575 −97 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 96 transits folded at one period: T0 2455674.21915 ± 0.000853, P 10.2221525 ± 0.0000212 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-200 c folded, Kepler](figures/Kepler-200_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-200 b, Kepler-200 c subtracted; 123,057 points over 1849.77 d, white noise 8570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.26049 d | 7875 | 2.36 | 7.734 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 69.61344 d | 7875 | 2.36 | 7.734 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 42.14136 d | 6608 | 0.781 | 7.305 | 5 | candidate |
| 58.516 d | 6879 | 1.55 | 7.228 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 74.80573 d | 6486 | 3.05 | 7.093 | 2 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-200 b, Kepler-200 c subtracted; 170,173 points over 1426.42 d, white noise 196.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.28367 d | 127.8 | 3.07 | 5.245 | 13 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 8, 5.5σ; another planet's transit or a gap's edge?)) |
| 100.0062 d | 253 | 1.5 | 5.029 | 6 | candidate (single event: one transit carries 56% of the SNR²) |
| 47.40532 d | 136.5 | 1.77 | 4.785 | 17 | candidate (one transit deviates (epoch 4, 3.3σ; another planet's transit or a gap's edge?)) |
| 63.6003 d | 151.2 | 1.96 | 4.774 | 13 | candidate |
| 81.65907 d | 90.41 | 5.71 | 4.766 | 12 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

