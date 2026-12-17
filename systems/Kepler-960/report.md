# Kepler-960

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123357476 | 11 | 30 min, 2 min | 170,102 | 2458683 to 2460559 |
| Kepler | kplr009872283 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-960 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | not recovered (fold SNR 5.43) | — | — | — | — | — | — | — | not run |
| Kepler | 426 | folded (SNR 92.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 461 transits folded at one period: T0 2455695.28365 ± 0.00104, P 3.1268590 ± 0.00000771 d, 650 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-960 b subtracted; 169,353 points over 1875.84 d, white noise 8284 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.14672 d | 4562 | 6.57 | 10.61 | 4 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 16.8) |
| 74.82965 d | 5362 | 5.1 | 10.29 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 24, 3.7σ; another planet's transit or a gap's edge?)) |
| 65.92719 d | 6590 | 3.95 | 9.889 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 16, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (8783 and 3210 ppm): an eclipsing binary at 131.8544 d?) |
| 93.40192 d | 5152 | 5.1 | 9.743 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 19, 4.0σ; another planet's transit or a gap's edge?)) |
| 64.77996 d | 4748 | 6.05 | 9.173 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 17, -4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.1σ (1305 and 7907 ppm): an eclipsing binary at 129.5599 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-960 b subtracted; 64,553 points over 1459.45 d, white noise 195.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.29576 d | 138.4 | 3.96 | 9.019 | 26 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 5.1) |
| 1.746094 d | 39.98 | 1.59 | 8.963 | 748 | threshold (inconsistent depths: χ²/dof 1.6) |
| 18.76563 d | 84.07 | 3.54 | 8.61 | 73 | threshold (inconsistent depths: χ²/dof 3.0) |
| 3.492187 d | 48.83 | 1.57 | 7.633 | 366 | alias (inconsistent depths: χ²/dof 1.7) |
| 1.072329 d | 26.45 | 1.27 | 6.709 | 698 | candidate (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

