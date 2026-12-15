# Kepler-1526

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120425617 | 3 | 2 min | 50,842 | 2460313 to 2460533 |
| Kepler | kplr003728432 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1526 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 342 | folded (SNR 34.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 369 transits folded at one period: T0 2455693.93608 ± 0.00152, P 3.9086374 ± 0.0000141 d, 699 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1526 b subtracted; 50,530 points over 220.278 d, white noise 37840 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.7137 d | 19910 | 3.21 | 9.156 | 5 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 11, 5.1σ; another planet's transit or a gap's edge?)) |
| 17.63776 d | 21500 | 2.62 | 8.248 | 4 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 9, 4.9σ; another planet's transit or a gap's edge?)) |
| 24.22473 d | 21480 | 2.69 | 7.264 | 3 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 7, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (48562 and 9827 ppm): an eclipsing binary at 48.4495 d?) |
| 23.13374 d | 23170 | 6.24 | 7.256 | 2 | candidate (single event: one transit carries 97% of the SNR²) |
| 22.4488 d | 19460 | 2.85 | 6.864 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 7, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.5σ (47854 and 7890 ppm): an eclipsing binary at 44.8976 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1526 b subtracted; 64,561 points over 1459.45 d, white noise 630.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.23845 d | 373.7 | 1.57 | 6.344 | 43 | candidate |
| 3.95929 d | 168.8 | 0.798 | 5.583 | 0 |  (0 transits with data) |
| 0.8963516 d | 146.7 | 0.231 | 5.46 | 0 |  (0 transits with data) |
| 2.773975 d | 176.9 | 0.49 | 5.309 | 0 |  (0 transits with data) |
| 1.554726 d | 142 | 0.404 | 5.269 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

