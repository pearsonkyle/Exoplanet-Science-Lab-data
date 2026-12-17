# Kepler-528

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271877680 | 8 | 30 min, 2 min, 3 min | 100,028 | 2458683 to 2460367 |
| Kepler | kplr010545066 | 15 | 29 min, 59 s | 171,855 | 2454965 to 2456424 |

## Kepler-528 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 31.2) | — | 0.01683 +0.00036 −0.00036 | 89.52 +0.33 −0.48 | 0.234 +0.201 −0.157 | 27.68 +0.93 −1.84 | 5.376 +0.095 −0.091 | 283 +12 −12 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 58 transits folded at one period: T0 2455703.12848 ± 0.00486, P 19.7829379 ± 0.000228 d, 268 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-528 b folded, Kepler](figures/Kepler-528_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-528 b subtracted; 99,713 points over 1684.07 d, white noise 15570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.06553 d | 22670 | 6.6 | 8.399 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 75.1621 d | 22910 | 6.62 | 8.205 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 95.80224 d | 32490 | 3.68 | 7.711 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 85.7178 d | 32470 | 3.68 | 7.708 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 41.13709 d | 16890 | 2.22 | 7.312 | 4 | candidate (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (34440 and 13959 ppm): an eclipsing binary at 82.2742 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-528 b subtracted; 171,421 points over 1459.45 d, white noise 177 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.79326 d | 115.5 | 4.06 | 6.382 | 16 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 20, 5.6σ; another planet's transit or a gap's edge?)) |
| 86.09551 d | 209.1 | 1.77 | 5.875 | 10 | alias (inconsistent depths: χ²/dof 5.4) |
| 98.60383 d | 123.9 | 4.83 | 5.693 | 9 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 12, 5.9σ; another planet's transit or a gap's edge?)) |
| 38.85957 d | 105.5 | 1.77 | 4.758 | 25 | alias (single event: one transit carries 51% of the SNR²) |
| 30.68737 d | 121.7 | 0.969 | 4.715 | 3 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

