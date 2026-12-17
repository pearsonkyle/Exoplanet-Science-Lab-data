# Kepler-567

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28231454 | 5 | 2 min | 88,446 | 2460313 to 2460584 |
| Kepler | kplr010934674 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-567 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.6) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 33.4) | — | 0.02291 +0.00048 −0.00053 | 89.33 +0.23 −0.17 | 0.379 +0.079 −0.120 | 32.56 +1.36 −1.16 | 3.682 +0.049 −0.044 | 525 +22 −24 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455697.45327 ± 0.00319, P 16.5429695 ± 0.000125 d, 539 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-567 b folded, Kepler](figures/Kepler-567_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-567 b subtracted; 87,981 points over 271.472 d, white noise 17870 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.18835 d | 4442 | 3.24 | 5.864 | 8 | unstable |
| 76.64267 d | 10510 | 1.99 | 5.776 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 33.51696 d | 6173 | 2.1 | 5.396 | 5 | candidate |
| 12.8177 d | 4421 | 1.93 | 5.32 | 10 | candidate |
| 25.64783 d | 5096 | 2.87 | 5.314 | 5 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-567 b subtracted; 51,558 points over 1459.45 d, white noise 300.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.01101 d | 183.6 | 4.46 | 5.672 | 13 | candidate |
| 26.81753 d | 178.2 | 1.47 | 5.345 | 34 | candidate |
| 25.93892 d | 150.4 | 1.65 | 5.187 | 41 | candidate (one transit deviates (epoch 53, 5.4σ; another planet's transit or a gap's edge?)) |
| 40.3634 d | 172.8 | 1.75 | 4.795 | 25 | candidate |
| 26.436 d | 121.5 | 2.26 | 4.754 | 39 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

