# Kepler-575

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121022533 | 3 | 2 min | 50,714 | 2460313 to 2460533 |
| Kepler | kplr002557816 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-575 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 141 | folded (SNR 36.1) | — | 0.02153 +0.00054 −0.00057 | 88.54 +0.36 −0.29 | 0.484 +0.075 −0.100 | 19.11 +0.90 −0.84 | 3.373 +0.089 −0.073 | 463 +23 −24 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 154 transits folded at one period: T0 2455694.11250 ± 0.0028, P 9.3789433 ± 0.0000623 d, 461 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-575 b folded, Kepler](figures/Kepler-575_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-575 b subtracted; 50,415 points over 220.279 d, white noise 21660 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.56965 d | 17880 | 2.56 | 7.962 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 14.49665 d | 9436 | 4.25 | 7.757 | 4 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 15, 3.9σ; another planet's transit or a gap's edge?)) |
| 26.1052 d | 7288 | 4.41 | 6.217 | 4 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 8, 4.6σ; another planet's transit or a gap's edge?)) |
| 6.54461 d | 3495 | 4.29 | 5.61 | 12 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 33, 6.2σ; another planet's transit or a gap's edge?)) |
| 19.34323 d | 7042 | 3.91 | 5.512 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 11, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-575 b subtracted; 64,586 points over 1459.45 d, white noise 344.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8318889 d | 88.43 | 0.223 | 6.134 | 0 |  (0 transits with data) |
| 17.39257 d | 133.5 | 1.77 | 5.896 | 81 | candidate |
| 2.992994 d | 104.5 | 0.519 | 5.794 | 0 |  (0 transits with data) |
| 14.05207 d | 130.4 | 1.52 | 5.696 | 90 | alias |
| 1.837474 d | 70.08 | 0.632 | 5.532 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
