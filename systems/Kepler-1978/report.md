# Kepler-1978

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120693914 | 6 | 2 min | 107,284 | 2459391 to 2460533 |
| Kepler | kplr002832589 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1978 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | folded (SNR 36) | — | 0.02907 +0.00074 −0.00073 | 89.37 +0.42 −0.50 | 0.263 +0.176 −0.174 | 23.88 +0.98 −1.53 | 3.436 +0.073 −0.067 | 845 +44 −42 | ok, 122 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455696.67220 ± 0.00299, P 10.8496575 ± 0.0000769 d, 861 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1978 b folded, Kepler](figures/Kepler-1978_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1978 b subtracted; 106,864 points over 1142.48 d, white noise 33480 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.84967 d | 21140 | 4.32 | 8.813 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 95.1802 d | 15840 | 7.13 | 8.702 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 76.0278 d | 31030 | 1.86 | 7.495 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 17.90762 d | 9972 | 2.29 | 6.479 | 9 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 61, 4.6σ; another planet's transit or a gap's edge?)) |
| 8.516938 d | 13440 | 0.643 | 6.376 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1978 b subtracted; 64,574 points over 1459.45 d, white noise 598.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.433711 d | 207.9 | 0.851 | 9.229 | 0 | threshold (0 transits with data) |
| 77.14041 d | 564.7 | 3.11 | 8.25 | 17 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 6, 9.8σ; another planet's transit or a gap's edge?)) |
| 87.97045 d | 521.3 | 3.88 | 7.777 | 14 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 5, 10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (724 and 313 ppm): an eclipsing binary at 175.9409 d?) |
| 45.39583 d | 391.1 | 2.88 | 7.522 | 31 | threshold (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 11, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (612 and 225 ppm): an eclipsing binary at 90.7917 d?) |
| 4.867422 d | 217.4 | 0.878 | 6.873 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

