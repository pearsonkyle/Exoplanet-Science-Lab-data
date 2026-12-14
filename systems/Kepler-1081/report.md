# Kepler-1081

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122066167 | 9 | 30 min, 10 min, 2 min | 87,076 | 2458685 to 2460559 |
| Kepler | kplr006035124 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1081 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 1.91) | — | — | — | — | — | — | — | not run |
| Kepler | 348 | folded (SNR 23.2) | — | 0.00953 +0.00440 −0.00275 | 86.67 +1.95 −2.21 | 0.690 +0.469 −0.405 | 11.80 +0.97 −0.84 | 1.822 +0.564 −1.822 | 91 +103 −45 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 374 transits folded at one period: T0 2455692.57499 ± 0.00168, P 3.8569151 ± 0.0000154 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1081 b folded, Kepler](figures/Kepler-1081_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1081 b subtracted; 86,561 points over 1874.45 d, white noise 28170 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.67983 d | 235400 | 2.89 | 22.84 | 2 | threshold (single event: one transit carries 66% of the SNR²) |
| 97.21366 d | 185500 | 2.66 | 20.9 | 2 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 7, 4.3σ; another planet's transit or a gap's edge?)) |
| 90.16939 d | 248600 | 2.08 | 20.44 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 64.80911 d | 156700 | 2.66 | 19.31 | 3 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 49.3; odd/even depths differ by 8.0σ; odd/even depths differ by 7.8σ (186505 and 16393 ppm): an eclipsing binary at 129.6182 d?) |
| 79.11564 d | 195000 | 0.785 | 18.16 | 1 |  (1 transit with data; odd/even depths differ by 6.9σ (17755 and 194866 ppm): an eclipsing binary at 158.2313 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1081 b subtracted; 64,595 points over 1459.45 d, white noise 153.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.64703 d | 77.55 | 2.29 | 6.328 | 44 | candidate |
| 34.40809 d | 102.6 | 1.41 | 6.136 | 33 | alias |
| 5.704067 d | 56.87 | 0.772 | 6.127 | 0 |  (0 transits with data) |
| 0.7042671 d | 27.63 | 0.33 | 5.627 | 0 |  (0 transits with data) |
| 2.283045 d | 26.6 | 1.14 | 5.595 | 181 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

