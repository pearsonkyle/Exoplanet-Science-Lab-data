# Kepler-1782

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123202646 | 7 | 30 min, 10 min, 2 min | 46,053 | 2458683 to 2460506 |
| Kepler | kplr008142942 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1782 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 234 | folded (SNR 51.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 253 transits folded at one period: T0 2455692.19015 ± 0.000996, P 5.7562329 ± 0.0000136 d, 482 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1782 b subtracted; 45,761 points over 1822.93 d, white noise 5181 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.08342 d | 6537 | 3.27 | 7.064 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 60.46942 d | 5876 | 3.26 | 6.435 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 54.65568 d | 5005 | 3.54 | 6.141 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 7.517876 d | 2171 | 1 | 5.473 | 20 | candidate |
| 13.53076 d | 1904 | 3.16 | 5.453 | 11 | alias (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1782 b subtracted; 64,556 points over 1459.45 d, white noise 189.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.76. Listed: 99.52459 d (333.3 ppm, SNR 15.25, 12 transits); 77.14256 d (224.2 ppm, SNR 13.49, 19 transits); 56.3716 d (251.3 ppm, SNR 12.78, 21 transits); 53.43867 d (184.5 ppm, SNR 12.33, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.52459 d | 333.3 | 3.94 | 15.25 | 12 | threshold (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 125.4; odd/even depths differ by 13.1σ; odd/even depths differ by 13.0σ (605 and 37 ppm): an eclipsing binary at 199.0492 d?) |
| 77.14256 d | 224.2 | 4.44 | 13.49 | 19 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 81.7; odd/even depths differ by 8.7σ; odd/even depths differ by 8.7σ (81 and 370 ppm): an eclipsing binary at 154.2851 d?) |
| 56.3716 d | 251.3 | 2.76 | 12.78 | 21 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 17, 33.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.6σ (328 and 142 ppm): an eclipsing binary at 112.7432 d?) |
| 53.43867 d | 184.5 | 3.93 | 12.33 | 25 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 18, 37.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (76 and 291 ppm): an eclipsing binary at 106.8773 d?) |
| 26.71281 d | 93.65 | 4.68 | 9.599 | 50 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 32.9; odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (162 and 32 ppm): an eclipsing binary at 53.4256 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

