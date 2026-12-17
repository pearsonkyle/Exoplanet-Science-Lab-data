# Kepler-838

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351909828 | 3 | 2 min | 46,112 | 2460480 to 2460559 |
| Kepler | kplr009391506 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-838 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 33.7) | — | 0.02253 +0.00043 −0.00045 | 89.50 +0.36 −0.40 | 0.231 +0.160 −0.162 | 26.17 +0.73 −1.38 | 4.571 +0.059 −0.045 | 507 +20 −20 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 93 transits folded at one period: T0 2455691.97794 ± 0.00396, P 15.7495331 ± 0.000148 d, 500 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-838 b folded, Kepler](figures/Kepler-838_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-838 b subtracted; 45,858 points over 79.3177 d, white noise 25490 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.79316 d | 19370 | 2 | 7.12 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 13.63954 d | 12810 | 1.93 | 6.365 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 12.95943 d | 10100 | 2.5 | 6.162 | 5 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 2, 3.6σ; another planet's transit or a gap's edge?)) |
| 17.0394 d | 10720 | 2.29 | 6.066 | 4 | unstable (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 1, 3.7σ; another planet's transit or a gap's edge?)) |
| 8.884917 d | 11460 | 1.1 | 5.86 | 8 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-838 b subtracted; 64,569 points over 1459.45 d, white noise 366.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.98651 d | 218.6 | 1.18 | 5.458 | 17 | candidate |
| 9.507927 d | 121.6 | 1.19 | 5.409 | 58 | alias |
| 12.33944 d | 161.8 | 0.862 | 5.31 | 0 |  (0 transits with data) |
| 7.594258 d | 102.3 | 1.25 | 5.26 | 102 | candidate |
| 1.43896 d | 65.03 | 0.556 | 5.1 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

