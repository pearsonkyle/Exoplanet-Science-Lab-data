# Kepler-843

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27774043 | 4 | 2 min | 67,371 | 2460368 to 2460584 |
| Kepler | kplr011254382 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-843 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 656 | folded (SNR 43.5) | — | 0.02034 +0.00084 −0.00058 | 86.85 +2.17 −2.44 | 0.366 +0.207 −0.245 | 6.59 +0.46 −0.73 | 2.270 +0.057 −0.046 | 414 +35 −23 | ok, 269 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 700 transits folded at one period: T0 2455693.81002 ± 0.00194, P 2.0538743 ± 0.00000945 d, 449 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-843 b folded, Kepler](figures/Kepler-843_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-843 b subtracted; 67,028 points over 216.64 d, white noise 29630 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.375587 d | 12510 | 0.833 | 5.81 | 10 | candidate |
| 25.25722 d | 15610 | 1.26 | 5.702 | 4 | candidate |
| 6.715592 d | 11730 | 0.686 | 5.396 | 12 | candidate |
| 1.102287 d | 6202 | 0.316 | 5.195 | 87 | candidate |
| 0.6725198 d | 1555 | 3 | 5.11 | 140 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-843 b subtracted; 64,561 points over 1459.45 d, white noise 460.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.68212 d | 348.8 | 4.62 | 7.31 | 13 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 5, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (506 and 187 ppm): an eclipsing binary at 191.3642 d?) |
| 41.82878 d | 268.2 | 2.34 | 6.646 | 35 | candidate (one transit deviates (epoch 12, 7.0σ; another planet's transit or a gap's edge?)) |
| 5.028146 d | 169.7 | 0.734 | 6.316 | 0 |  (0 transits with data) |
| 1.516393 d | 112.4 | 0.419 | 5.752 | 0 |  (0 transits with data) |
| 0.8195695 d | 54.72 | 0.753 | 5.085 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

