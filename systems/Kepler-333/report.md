# Kepler-333

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137556197 | 4 | 2 min | 73,138 | 2460313 to 2460559 |
| Kepler | kplr005706966 | 17 | 29 min, 59 s | 162,447 | 2454965 to 2456391 |

## Kepler-333 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 27.7) | — | 0.01962 +0.00042 −0.00051 | 88.93 +0.18 −0.14 | 0.524 +0.048 −0.076 | 28.16 +1.06 −0.96 | 2.973 +0.077 −0.040 | 385 +17 −20 | ok, 97 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455673.12549 ± 0.00264, P 12.5511734 ± 0.0000804 d, 354 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-333 b folded, Kepler](figures/Kepler-333_b_kepler_fold.svg)

## Kepler-333 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.65) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 16.3) | — | 0.01647 +0.00069 −0.00058 | 89.40 +0.15 −0.13 | 0.458 +0.085 −0.106 | 43.74 +1.52 −1.49 | 3.828 +0.130 −0.151 | 271 +23 −19 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 56 transits folded at one period: T0 2455665.98175 ± 0.0032, P 24.0883453 ± 0.000187 d, 270 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-333 c folded, Kepler](figures/Kepler-333_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-333 b, Kepler-333 c subtracted; 72,765 points over 246.344 d, white noise 15620 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.02054 d | 9202 | 0.53 | 5.722 | 8 | residue |
| 0.812818 d | 3256 | 0.268 | 5.618 | 122 | candidate |
| 8.680315 d | 10830 | 0.233 | 5.479 | 12 | candidate |
| 4.579499 d | 5478 | 0.521 | 5.467 | 21 | alias |
| 8.236014 d | 3814 | 1.55 | 4.969 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-333 b, Kepler-333 c subtracted; 161,896 points over 1426.42 d, white noise 286.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.99732 d | 306 | 1.95 | 7.14 | 13 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 1, 6.1σ; another planet's transit or a gap's edge?)) |
| 48.15881 d | 126.2 | 6.05 | 6.818 | 24 | residue |
| 11.53672 d | 141.2 | 0.941 | 6.383 | 7 | alias |
| 21.33451 d | 97.52 | 3.46 | 6.332 | 60 | alias (one transit deviates (epoch 6, 7.0σ; another planet's transit or a gap's edge?)) |
| 19.65881 d | 137.6 | 1.68 | 6.32 | 59 | alias (one transit deviates (epoch 71, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

