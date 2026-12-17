# Kepler-408

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48450369 | 11 | 2 min | 188,887 | 2458683 to 2460559 |
| Kepler | kplr010963065 | 31 | 29 min, 59 s | 1,133,183 | 2454954 to 2456424 |

## Kepler-408 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 109 | not recovered (fold SNR 5.05) | — | — | — | — | — | — | — | not run |
| Kepler | 371 | folded (SNR 23.3) | — | 0.00602 +0.00035 −0.00028 | 81.70 +0.38 −0.40 | 0.910 +0.010 −0.012 | 6.30 +0.24 −0.22 | 1.294 +0.055 −0.047 | 36 +4 −3 | ok, 156 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 399 transits folded at one period: T0 2455687.93290 ± 0.00114, P 2.4650227 ± 0.00000665 d, 29.5 ppm in the fold.

Kepler fit: 156 of 311 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-408 b folded, Kepler](figures/Kepler-408_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-408 b subtracted; 188,048 points over 1875.85 d, white noise 483.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.79238 d | 243 | 3.64 | 7.045 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 83.92565 d | 273 | 3.06 | 6.734 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 81.32602 d | 200.1 | 2.84 | 6.675 | 4 | candidate |
| 75.94272 d | 236.1 | 3.08 | 6.626 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 57.6993 d | 212.3 | 2.61 | 6.512 | 4 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-408 b subtracted; 1,128,342 points over 1470.43 d, white noise 71.81 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.82. Listed: 64.88366 d (204.3 ppm, SNR 18.94, 12 transits); 98.35663 d (233.5 ppm, SNR 17.39, 6 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.10181 d | 225.2 | 0.521 | 20.38 | 11 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 410.8; odd/even depths differ by 16.6σ; odd/even depths differ by 16.0σ (31 and 387 ppm): an eclipsing binary at 162.2036 d?) |
| 64.88366 d | 204.3 | 0.484 | 18.94 | 12 | threshold (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 373.3; odd/even depths differ by 4.3σ; odd/even depths differ by 3.4σ (168 and 242 ppm): an eclipsing binary at 129.7673 d?; odd/even transits offset by 10.3 min (9.3σ): an eccentric eclipsing binary at 129.7673 d?) |
| 77.70228 d | 189.9 | 0.797 | 18.46 | 8 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 467.0; odd/even depths differ by 14.2σ; odd/even depths differ by 12.7σ (84 and 344 ppm): an eclipsing binary at 155.4046 d?; odd/even transits offset by 16.6 min (5.7σ): an eccentric eclipsing binary at 155.4046 d?) |
| 86.44585 d | 229.5 | 0.69 | 18.05 | 6 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 60.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.4σ; odd/even depths differ by 29.0σ (890 and 25 ppm): an eclipsing binary at 172.8917 d?) |
| 98.35663 d | 233.5 | 0.665 | 17.39 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 62.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.7σ (16 and 388 ppm): an eclipsing binary at 196.7133 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

