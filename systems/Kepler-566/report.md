# Kepler-566

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159727092 | 2 | 2 min | 33,670 | 2460507 to 2460559 |
| Kepler | kplr010599206 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-566 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 32.4) | — | 0.02469 +0.00057 −0.00055 | 89.08 +0.12 −0.11 | 0.616 +0.043 −0.054 | 38.31 +1.72 −1.53 | 3.009 +0.051 −0.056 | 610 +28 −27 | ok, 72 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455693.27245 ± 0.00237, P 18.4279769 ± 0.000104 d, 588 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-566 b folded, Kepler](figures/Kepler-566_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-566 b subtracted; 33,510 points over 52.6539 d, white noise 21700 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.90837 d | 24870 | 0.861 | 7.666 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 16.22569 d | 24560 | 0.757 | 7.118 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 12.52368 d | 19950 | 0.437 | 6.857 | 5 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 1, 3.6σ; another planet's transit or a gap's edge?)) |
| 25.45466 d | 19840 | 0.954 | 6.237 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 16.77905 d | 23130 | 0.413 | 6.2 | 3 | unstable (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-566 b subtracted; 64,607 points over 1459.45 d, white noise 319.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.9859 d | 232.4 | 3.06 | 6.578 | 17 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 10, 6.9σ; another planet's transit or a gap's edge?)) |
| 70.13411 d | 239.3 | 2.39 | 6.365 | 19 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 12, 7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (115 and 351 ppm): an eclipsing binary at 140.2682 d?) |
| 33.69202 d | 173.8 | 1.79 | 5.916 | 41 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 25, 7.4σ; another planet's transit or a gap's edge?)) |
| 11.66889 d | 135 | 1.02 | 5.866 | 9 | candidate |
| 7.278125 d | 120.7 | 0.803 | 5.799 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

