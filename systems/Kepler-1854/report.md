# Kepler-1854

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120825566 | 2 | 2 min | 34,436 | 2460480 to 2460533 |
| Kepler | kplr001849702 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1854 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 14.1) | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 37 transits folded at one period: T0 2455705.60067 ± 0.00201, P 39.8309925 ± 0.00019 d, 320 ppm in the fold.

Kepler fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1854 b folded, Kepler](figures/Kepler-1854_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1854 b subtracted; 34,229 points over 53.2487 d, white noise 9355 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.56373 d | 8195 | 0.925 | 6.553 | 3 | candidate |
| 23.88106 d | 7610 | 1.55 | 6.436 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 23.12498 d | 9977 | 1.53 | 6.363 | 2 | candidate (single event: one transit carries 86% of the SNR²) |
| 14.62823 d | 5374 | 1.55 | 6.209 | 4 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 1, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (8623 and 1772 ppm): an eclipsing binary at 29.2565 d?) |
| 16.79179 d | 7753 | 1.44 | 6.042 | 3 | candidate (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1854 b subtracted; 64,567 points over 1459.45 d, white noise 254.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.47639 d | 149.7 | 1.53 | 5.996 | 45 | candidate |
| 7.675954 d | 95.38 | 0.938 | 5.987 | 0 |  (0 transits with data) |
| 6.252277 d | 100.4 | 0.631 | 5.755 | 0 |  (0 transits with data) |
| 0.9010945 d | 53.52 | 0.332 | 5.722 | 0 |  (0 transits with data) |
| 2.362307 d | 67.71 | 0.494 | 5.525 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

