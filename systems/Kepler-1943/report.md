# Kepler-1943

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138100223 | 8 | 10 min, 2 min | 87,646 | 2459391 to 2460559 |
| Kepler | kplr005881120 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1943 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 3.87) | — | — | — | — | — | — | — | not run |
| Kepler | 278 | folded (SNR 12.1) | — | 0.00671 +0.00030 −0.00029 | 87.89 +1.34 −1.45 | 0.289 +0.177 −0.182 | 7.79 +0.37 −0.39 | 4.558 +0.200 −0.248 | 45 +4 −4 | ok, 277 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 298 transits folded at one period: T0 2455695.83264 ± 0.00345, P 4.8502389 ± 0.0000398 d, 48.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1943 b folded, Kepler](figures/Kepler-1943_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1943 b subtracted; 87,264 points over 1168.56 d, white noise 8722 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.50261 d | 51320 | 0.637 | 16.17 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (60392 and 25226 ppm): an eclipsing binary at 133.0052 d?) |
| 86.96496 d | 51320 | 0.637 | 16.17 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (60393 and 25226 ppm): an eclipsing binary at 173.9299 d?) |
| 57.27756 d | 46040 | 0.761 | 15.92 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -4.6σ; another planet's transit or a gap's edge?)) |
| 78.44577 d | 49000 | 0.666 | 15.83 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -4.3σ; another planet's transit or a gap's edge?)) |
| 99.84005 d | 48700 | 0.667 | 15.76 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (59271 and 22853 ppm): an eclipsing binary at 199.6801 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1943 b subtracted; 64,580 points over 1459.45 d, white noise 164 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.95497 d | 142.6 | 1.6 | 7.137 | 27 | threshold |
| 3.569118 d | 62.81 | 0.429 | 5.957 | 0 |  (0 transits with data) |
| 94.66741 d | 119.6 | 2.87 | 5.928 | 14 | candidate |
| 3.077681 d | 39.82 | 0.745 | 5.408 | 0 |  (0 transits with data) |
| 1.180127 d | 28.59 | 0.545 | 5.308 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

