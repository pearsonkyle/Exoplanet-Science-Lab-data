# Kepler-1945

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123408849 | 9 | 30 min, 2 min | 124,320 | 2458683 to 2460533 |
| Kepler | kplr006752002 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1945 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 218 | folded (SNR 17.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 241 transits folded at one period: T0 2455687.32871 ± 0.00107, P 6.0800371 ± 0.0000154 d, 150 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1945 b subtracted; 123,765 points over 1849.77 d, white noise 6507 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.50099 d | 8569 | 2.78 | 11.29 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 68.76666 d | 6880 | 3.92 | 11.22 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 57.67527 d | 4091 | 3.92 | 9.826 | 4 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 31, 4.5σ; another planet's transit or a gap's edge?)) |
| 71.06057 d | 4655 | 2.8 | 9.004 | 4 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 16.9) |
| 88.82572 d | 4652 | 2.8 | 8.991 | 4 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 16.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1945 b subtracted; 65,033 points over 1470.42 d, white noise 164.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.66. Listed: 98.5511 d (231.3 ppm, SNR 10.86, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.5511 d | 231.3 | 3.09 | 10.86 | 14 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 30.8; odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (161 and 311 ppm): an eclipsing binary at 197.1022 d?) |
| 69.53014 d | 185.7 | 2.37 | 9.244 | 20 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 14, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (126 and 252 ppm): an eclipsing binary at 139.0603 d?) |
| 49.27685 d | 111.3 | 4.6 | 9.104 | 27 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 17.8; odd/even depths differ by 6.2σ; odd/even depths differ by 6.3σ (33 and 188 ppm): an eclipsing binary at 98.5537 d?) |
| 51.8683 d | 146.8 | 2.97 | 8.996 | 25 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 19, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (199 and 95 ppm): an eclipsing binary at 103.7366 d?) |
| 66.41052 d | 254.2 | 1.39 | 8.926 | 17 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 15, 13.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
