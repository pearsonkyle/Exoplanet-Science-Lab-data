# Kepler-1432

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27532128 | 4 | 2 min | 67,607 | 2460368 to 2460584 |
| Kepler | kplr011720424 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1432 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 9.62) | — | 0.01651 +0.00086 −0.00098 | 88.07 +0.26 −0.23 | 0.783 +0.039 −0.056 | 23.20 +1.84 −1.56 | 5.108 +0.253 −0.216 | 272 +29 −32 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455700.86192 ± 0.00534, P 23.9106854 ± 0.000303 d, 214 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1432 b folded, Kepler](figures/Kepler-1432_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1432 b subtracted; 67,250 points over 216.64 d, white noise 59130 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.66107 d | 48020 | 2.11 | 6.689 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 17.96879 d | 13260 | 6.98 | 5.794 | 6 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 9.1) |
| 22.64997 d | 29450 | 1.79 | 5.71 | 4 | unstable |
| 14.21771 d | 18150 | 3.1 | 5.543 | 6 | alias |
| 19.65586 d | 23130 | 2.12 | 5.45 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1432 b subtracted; 64,550 points over 1459.45 d, white noise 470.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.563215 d | 212.4 | 0.775 | 6.265 | 0 |  (0 transits with data) |
| 18.75082 d | 348.5 | 0.617 | 6.133 | 0 |  (0 transits with data) |
| 14.95561 d | 250.7 | 0.802 | 5.886 | 0 |  (0 transits with data) |
| 16.40637 d | 161.4 | 1.84 | 5.287 | 78 | candidate |
| 2.963765 d | 80.51 | 1.13 | 4.918 | 136 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

