# Kepler-1611

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27846759 | 6 | 2 min | 101,012 | 2460313 to 2460584 |
| Kepler | kplr011671579 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1611 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 266 | folded (SNR 8.79) | — | 0.00786 +0.00044 −0.00043 | 89.06 +0.68 −0.96 | 0.184 +0.191 −0.131 | 11.38 +1.05 −0.92 | 3.394 +0.297 −0.319 | 62 +7 −7 | ok, 266 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 280 transits folded at one period: T0 2455696.59395 ± 0.00604, P 5.1761834 ± 0.0000741 d, 53.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1611 b folded, Kepler](figures/Kepler-1611_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1611 b subtracted; 100,471 points over 271.472 d, white noise 14360 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.94411 d | 6242 | 4.81 | 6.832 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 16.8761 d | 2919 | 4.81 | 5.773 | 7 | candidate (single event: one transit carries 60% of the SNR²) |
| 4.71722 d | 1616 | 3.41 | 5.587 | 30 | alias |
| 30.75311 d | 6456 | 1.59 | 5.454 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 15.98929 d | 2556 | 4.34 | 5.356 | 10 | candidate (one transit deviates (epoch 1, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1611 b subtracted; 64,562 points over 1459.45 d, white noise 267.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.91113 d | 140.7 | 1.17 | 5.838 | 26 | alias |
| 9.955657 d | 95.27 | 1.24 | 5.789 | 68 | candidate |
| 5.183885 d | 87.75 | 0.746 | 5.74 | 0 |  (0 transits with data) |
| 1.361341 d | 63.15 | 0.375 | 5.646 | 0 |  (0 transits with data) |
| 2.938113 d | 58.17 | 0.88 | 5.54 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

