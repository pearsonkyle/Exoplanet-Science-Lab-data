# Kepler-783

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159642390 | 11 | 30 min, 10 min, 2 min | 97,160 | 2458683 to 2460559 |
| Kepler | kplr010337517 | 16 | 29 min, 59 s | 114,991 | 2454965 to 2456424 |

## Kepler-783 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 1.96) | — | — | — | — | — | — | — | not run |
| Kepler | 281 | folded (SNR 10.4) | — | 0.00706 +0.00035 −0.00035 | 89.15 +0.58 −0.79 | 0.188 +0.173 −0.128 | 12.73 +0.41 −0.38 | 2.527 +0.088 −0.120 | 50 +5 −5 | ok, 279 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 320 transits folded at one period: T0 2455693.25278 ± 0.00263, P 4.2926606 ± 0.0000268 d, 51.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-783 b folded, Kepler](figures/Kepler-783_b_kepler_fold.svg)

## Kepler-783 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.43) | — | — | — | — | — | — | — | not run |
| Kepler | 173 | folded (SNR 54.7) | — | 0.02343 +0.00173 −0.00149 | 87.28 +0.17 −0.16 | 0.852 +0.028 −0.029 | 18.02 +0.63 −0.62 | 1.707 +0.099 −0.127 | 549 +84 −68 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455695.91182 ± 0.00138, P 7.0539397 ± 0.0000231 d, 456 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-783 c folded, Kepler](figures/Kepler-783_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-783 b, Kepler-783 c subtracted; 96,617 points over 1875.84 d, white noise 10130 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.14965 d | 11790 | 4.57 | 10.21 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 61.43397 d | 10620 | 4.57 | 9.972 | 3 | alias (single event: one transit carries 67% of the SNR²) |
| 55.64175 d | 7557 | 4.21 | 9.534 | 6 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 33, -3.2σ; another planet's transit or a gap's edge?)) |
| 62.06247 d | 9872 | 4.21 | 9.138 | 3 | alias (single event: one transit carries 79% of the SNR²) |
| 84.79055 d | 11540 | 4.21 | 9.125 | 2 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-783 b, Kepler-783 c subtracted; 114,710 points over 1459.45 d, white noise 175.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.14589 d | 58.28 | 2.91 | 7.718 | 114 | threshold |
| 72.91894 d | 142.7 | 1.93 | 5.936 | 17 | alias |
| 3.057762 d | 60.47 | 0.421 | 5.682 | 12 | alias |
| 3.970107 d | 38.05 | 1.31 | 5.581 | 213 | alias |
| 1.954882 d | 22.17 | 1.64 | 5.216 | 634 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

