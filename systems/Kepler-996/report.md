# Kepler-996

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351072172 | 3 | 2 min | 54,726 | 2460340 to 2460559 |
| Kepler | kplr006205228 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-996 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 1.36) | — | — | — | — | — | — | — | not run |
| Kepler | 353 | folded (SNR 33.8) | — | 0.01821 +0.00049 −0.00042 | 84.26 +0.44 −0.44 | 0.823 +0.022 −0.026 | 8.23 +0.41 −0.38 | 2.114 +0.066 −0.061 | 331 +18 −15 | ok, not converged, 350 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 381 transits folded at one period: T0 2455694.11461 ± 0.0018, P 3.7705920 ± 0.0000161 d, 268 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-996 b folded, Kepler](figures/Kepler-996_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-996 b subtracted; 54,479 points over 219.426 d, white noise 19120 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.08213 d | 18620 | 2.28 | 8.414 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 0.566199 d | 1116 | 7.47 | 8.07 | 140 | candidate (inconsistent depths: χ²/dof 1.7) |
| 32.8657 d | 12920 | 2.28 | 7.015 | 3 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 6, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (23560 and 9174 ppm): an eclipsing binary at 65.7314 d?) |
| 22.05817 d | 7854 | 2.86 | 5.485 | 4 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 8, 3.6σ; another planet's transit or a gap's edge?)) |
| 1.129426 d | 1591 | 4.15 | 5.219 | 69 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-996 b subtracted; 64,602 points over 1459.45 d, white noise 274.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.02577 d | 112.4 | 1.58 | 5.482 | 69 | candidate |
| 0.7534899 d | 43.36 | 0.389 | 5.33 | 0 |  (0 transits with data) |
| 1.959542 d | 54.7 | 0.63 | 5.314 | 0 |  (0 transits with data) |
| 0.5196909 d | 47.61 | 0.21 | 5.177 | 0 |  (0 transits with data) |
| 1.306558 d | 28.19 | 1.48 | 5.115 | 978 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

