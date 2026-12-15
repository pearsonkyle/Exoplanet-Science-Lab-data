# Kepler-1619

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279913760 | 10 | 30 min, 10 min, 2 min | 87,574 | 2458683 to 2460559 |
| Kepler | kplr008417078 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1619 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | not recovered (fold SNR 6.91) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.91; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1619 b subtracted; 87,120 points over 1875.84 d, white noise 3576 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.29. Listed: 82.56159 d (9578 ppm, SNR 10.38, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.42178 d | 47670 | 0.762 | 14.5 | 0 |  (0 transits with data) |
| 82.56159 d | 9578 | 1.69 | 10.38 | 2 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 13, 5.6σ; another planet's transit or a gap's edge?)) |
| 85.9024 d | 5601 | 2.36 | 9.609 | 3 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 21.6; odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (11701 and 3947 ppm): an eclipsing binary at 171.8048 d?) |
| 91.68148 d | 6702 | 1.83 | 9.085 | 3 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 3, 4.2σ; another planet's transit or a gap's edge?)) |
| 95.21388 d | 7534 | 1.84 | 8.871 | 2 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1619 b subtracted; 65,046 points over 1470.42 d, white noise 123 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.08624 d | 78.15 | 2.97 | 6.704 | 24 | candidate |
| 7.879564 d | 58.15 | 0.567 | 5.827 | 0 |  (0 transits with data) |
| 4.295643 d | 36.23 | 0.738 | 5.644 | 0 |  (0 transits with data) |
| 0.8754925 d | 28.72 | 0.236 | 5.549 | 0 |  (0 transits with data) |
| 1.431364 d | 21.97 | 0.621 | 5.398 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

