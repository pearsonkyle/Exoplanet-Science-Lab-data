# Kepler-1547

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164646094 | 9 | 30 min, 2 min | 123,041 | 2458683 to 2460533 |
| Kepler | kplr006755944 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1547 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 312 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 1496 | folded (SNR 20.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1620 transits folded at one period: T0 2455672.33235 ± 0.00107, P 0.6929793 ± 0.00000179 d, 53 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1547 b subtracted; 122,485 points over 1849.77 d, white noise 6024 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.38696 d | 3012 | 6.01 | 8.63 | 3 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (2341 and 6318 ppm): an eclipsing binary at 190.7739 d?) |
| 73.70811 d | 3139 | 6.01 | 8.546 | 3 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |
| 65.65735 d | 4567 | 3.03 | 8.311 | 3 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (1682 and 6154 ppm): an eclipsing binary at 131.3147 d?) |
| 74.8877 d | 5434 | 3.07 | 8.087 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 87.68111 d | 4344 | 2.81 | 8.074 | 3 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1547 b subtracted; 50,481 points over 1437.38 d, white noise 137.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9485536 d | 29.47 | 0.479 | 6.114 | 0 |  (0 transits with data) |
| 13.60711 d | 55.41 | 1.51 | 5.426 | 75 | candidate |
| 69.7689 d | 74.07 | 3.51 | 5.227 | 17 | candidate |
| 9.387266 d | 59.46 | 0.702 | 4.822 | 0 |  (0 transits with data) |
| 10.07705 d | 27.4 | 3.23 | 4.58 | 106 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

