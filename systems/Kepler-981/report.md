# Kepler-981

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158984916 | 3 | 2 min | 46,166 | 2460480 to 2460559 |
| Kepler | kplr010464050 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-981 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 305 | folded (SNR 45.5) | — | 0.02362 +0.00042 −0.00042 | 86.64 +0.27 −0.26 | 0.749 +0.027 −0.032 | 12.81 +0.56 −0.52 | 1.861 +0.044 −0.044 | 558 +20 −20 | ok, not converged, 305 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 324 transits folded at one period: T0 2455693.41392 ± 0.00161, P 4.4697580 ± 0.000017 d, 463 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-981 b folded, Kepler](figures/Kepler-981_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-981 b subtracted; 45,899 points over 79.3181 d, white noise 18310 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.70733 d | 13780 | 0.616 | 6.575 | 5 | candidate |
| 19.14222 d | 9748 | 1.39 | 6.207 | 4 | candidate (single event: one transit carries 68% of the SNR²) |
| 16.41365 d | 10420 | 1.03 | 5.748 | 4 | candidate (single event: one transit carries 73% of the SNR²) |
| 14.01436 d | 5556 | 2.3 | 5.637 | 6 | candidate |
| 6.353941 d | 6466 | 0.959 | 5.52 | 10 | alias (single event: one transit carries 53% of the SNR²; odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (3019 and 10549 ppm): an eclipsing binary at 12.7079 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-981 b subtracted; 64,595 points over 1459.45 d, white noise 281.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.2544 d | 352.1 | 2.36 | 8.356 | 14 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 7.7) |
| 54.74008 d | 279.8 | 1.97 | 8.215 | 25 | threshold (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 2, 7.9σ; another planet's transit or a gap's edge?)) |
| 48.25702 d | 128.9 | 7.74 | 7.829 | 27 | threshold (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 2, 9.9σ; another planet's transit or a gap's edge?)) |
| 53.09324 d | 129.9 | 7.81 | 7.495 | 23 | candidate (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 9.7) |
| 13.45753 d | 72.28 | 6.05 | 7.268 | 102 | threshold (inconsistent depths: χ²/dof 4.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

