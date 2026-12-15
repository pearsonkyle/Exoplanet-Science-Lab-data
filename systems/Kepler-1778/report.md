# Kepler-1778

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158433884 | 3 | 2 min | 47,216 | 2460480 to 2460559 |
| Kepler | kplr007948784 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1778 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.2) | — | — | — | — | — | — | — | not run |
| Kepler | 131 | folded (SNR 36) | — | 0.02350 +0.00059 −0.00065 | 87.87 +0.27 −0.28 | 0.730 +0.041 −0.050 | 19.63 +1.39 −1.29 | 2.822 +0.051 −0.050 | 552 +28 −30 | ok, 129 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 144 transits folded at one period: T0 2455694.43158 ± 0.00224, P 10.0874696 ± 0.0000537 d, 499 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1778 b folded, Kepler](figures/Kepler-1778_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1778 b subtracted; 46,962 points over 79.3178 d, white noise 25480 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.16202 d | 28560 | 5.22 | 12.05 | 2 | candidate (single event: one transit carries 100% of the SNR²) |
| 19.76825 d | 7328 | 7.46 | 8.397 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 8.7σ; another planet's transit or a gap's edge?)) |
| 20.49319 d | 8946 | 6.39 | 8.292 | 4 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 7.8σ; another planet's transit or a gap's edge?)) |
| 5.964079 d | 5278 | 3.75 | 7.095 | 12 | candidate (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 12.2) |
| 11.58828 d | 6385 | 4.25 | 7.004 | 7 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (2525 and 9662 ppm): an eclipsing binary at 23.1766 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1778 b subtracted; 64,574 points over 1459.45 d, white noise 321.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.623211 d | 72.78 | 0.478 | 5.652 | 0 |  (0 transits with data) |
| 4.221041 d | 94.43 | 0.73 | 5.619 | 0 |  (0 transits with data) |
| 8.249005 d | 104.1 | 1.04 | 5.271 | 20 | candidate |
| 3.75602 d | 84.99 | 0.684 | 5.186 | 0 |  (0 transits with data) |
| 3.014351 d | 75.86 | 0.687 | 5.146 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

