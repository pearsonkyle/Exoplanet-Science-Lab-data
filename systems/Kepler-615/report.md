# Kepler-615

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123492903 | 5 | 2 min | 81,875 | 2460313 to 2460559 |
| Kepler | kplr009631762 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-615 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.77) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 48) | — | 0.02242 +0.00047 −0.00049 | 89.11 +0.31 −0.26 | 0.413 +0.095 −0.132 | 26.58 +1.43 −1.33 | 2.784 +0.026 −0.024 | 503 +22 −22 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455692.16851 ± 0.00238, P 10.3558415 ± 0.0000585 d, 507 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-615 b folded, Kepler](figures/Kepler-615_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-615 b subtracted; 81,422 points over 246.346 d, white noise 10110 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.74902 d | 5901 | 1.41 | 6.718 | 4 | candidate (single event: one transit carries 67% of the SNR²) |
| 14.41838 d | 4391 | 1.33 | 5.958 | 6 | candidate (single event: one transit carries 73% of the SNR²) |
| 17.97694 d | 3346 | 2.07 | 5.867 | 7 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 9, 3.5σ; another planet's transit or a gap's edge?)) |
| 8.817963 d | 3521 | 0.924 | 5.479 | 12 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 19, 5.0σ; another planet's transit or a gap's edge?)) |
| 16.62726 d | 5030 | 0.705 | 5.355 | 7 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 10, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-615 b subtracted; 64,538 points over 1459.45 d, white noise 246 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.54008 d | 139.6 | 2.51 | 6.708 | 35 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 28, 10.2σ; another planet's transit or a gap's edge?)) |
| 74.48217 d | 207.3 | 2.12 | 6.422 | 17 | candidate |
| 8.516477 d | 90.32 | 1.03 | 5.953 | 15 | candidate |
| 9.335706 d | 90.7 | 1.15 | 5.844 | 48 | candidate |
| 4.02258 d | 72.84 | 0.664 | 5.541 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

