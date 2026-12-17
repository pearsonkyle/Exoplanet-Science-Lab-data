# Kepler-935

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271424795 | 2 | 2 min | 34,290 | 2460507 to 2460559 |
| Kepler | kplr009838949 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-935 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |
| Kepler | 278 | folded (SNR 29.6) | — | 0.01616 +0.00033 −0.00033 | 89.59 +0.27 −0.42 | 0.104 +0.106 −0.069 | 14.64 +0.29 −0.29 | 2.567 +0.042 −0.048 | 261 +11 −11 | ok, 266 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 296 transits folded at one period: T0 2455696.44382 ± 0.00218, P 4.8808395 ± 0.0000252 d, 268 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-935 b folded, Kepler](figures/Kepler-935_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-935 b subtracted; 34,099 points over 52.654 d, white noise 19050 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.647657 d | 6266 | 0.361 | 5.404 | 29 | candidate |
| 1.814995 d | 3888 | 0.937 | 5.234 | 27 | candidate |
| 0.8236449 d | 4621 | 0.316 | 5.207 | 56 | candidate |
| 3.412957 d | 7016 | 0.589 | 5.198 | 13 | candidate |
| 0.6022298 d | 4642 | 0.216 | 5.086 | 78 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-935 b subtracted; 64,543 points over 1459.45 d, white noise 301.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.08898 d | 342.1 | 1.27 | 7.591 | 12 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 18, 6.8σ; another planet's transit or a gap's edge?)) |
| 73.32269 d | 344.4 | 1.28 | 7.2 | 12 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 14, 6.8σ; another planet's transit or a gap's edge?)) |
| 84.13514 d | 256.6 | 2.67 | 6.814 | 15 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 12, 7.8σ; another planet's transit or a gap's edge?)) |
| 4.45791 d | 100.3 | 0.643 | 5.907 | 0 |  (0 transits with data) |
| 1.821045 d | 62.02 | 0.638 | 5.617 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

