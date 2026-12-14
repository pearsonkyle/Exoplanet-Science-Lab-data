# Kepler-1181

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394176812 | 9 | 30 min, 10 min, 2 min | 86,208 | 2458683 to 2460533 |
| Kepler | kplr004458082 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1181 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 265 | folded (SNR 10.4) | — | 0.01028 +0.00069 −0.00063 | 87.34 +1.82 −2.42 | 0.449 +0.253 −0.292 | 9.72 +1.12 −1.78 | 3.442 +0.209 −0.180 | 106 +15 −12 | ok, 264 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 288 transits folded at one period: T0 2455715.33422 ± 0.00292, P 4.8934183 ± 0.0000348 d, 113 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1181 b folded, Kepler](figures/Kepler-1181_b_kepler_fold.svg)

## Kepler-1181 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | folded (SNR 8.2) | — | 0.01114 +0.00152 −0.00132 | 87.37 +1.58 −1.53 | 0.773 +0.126 −0.346 | 16.52 +6.60 −4.27 | 2.612 +0.370 −0.292 | 124 +36 −28 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 159 transits folded at one period: T0 2455716.91826 ± 0.00232, P 8.9349504 ± 0.0000506 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1181 c folded, Kepler](figures/Kepler-1181_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1181 b, Kepler-1181 c subtracted; 85,703 points over 1849.77 d, white noise 5669 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 27.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.80328 d | 158300 | 5.76 | 76.34 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 67.2σ (6088 and 159055 ppm): an eclipsing binary at 169.6066 d?; odd/even transits offset by -169.8 min (9.2σ): an eccentric eclipsing binary at 169.6066 d?) |
| 93.80636 d | 22470 | 5.07 | 30.4 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 64.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 68.7σ; odd/even depths differ by 68.9σ (4556 and 167672 ppm): an eclipsing binary at 187.6127 d?) |
| 80.51426 d | 17750 | 5.46 | 27.49 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 67.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ (1085 and 17801 ppm): an eclipsing binary at 161.0285 d?) |
| 74.79805 d | 19050 | 5.5 | 27.14 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 66.7σ; another planet's transit or a gap's edge?)) |
| 94.77768 d | 16570 | 5.5 | 25.49 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 2553.1; odd/even depths differ by 71.3σ; odd/even depths differ by 72.2σ (2298 and 160847 ppm): an eclipsing binary at 189.5554 d?; odd/even transits offset by -126.5 min (4.6σ): an eccentric eclipsing binary at 189.5554 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1181 b, Kepler-1181 c subtracted; 62,967 points over 1421.19 d, white noise 136.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.93113 d | 72.84 | 8.48 | 5.677 | 94 | candidate |
| 2.362952 d | 28.13 | 8.28 | 5.246 | 550 | candidate (inconsistent depths: χ²/dof 1.3) |
| 0.8358491 d | 18.09 | 6.43 | 5.131 | 1577 | candidate (inconsistent depths: χ²/dof 1.3) |
| 0.7974648 d | 16.47 | 7.25 | 5.015 | 1646 | alias (inconsistent depths: χ²/dof 1.2) |
| 3.216728 d | 27.64 | 9.13 | 4.665 | 414 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

