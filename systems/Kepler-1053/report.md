# Kepler-1053

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137152419 | 8 | 30 min, 2 min | 130,395 | 2458683 to 2460559 |
| Kepler | kplr004056616 | 18 | 29 min | 65,265 | 2454954 to 2456424 |

## Kepler-1053 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 88 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| Kepler | 558 | folded (SNR 37.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 600 transits folded at one period: T0 2455689.73255 ± 0.00106, P 2.4143487 ± 0.00000604 d, 154 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1053 b subtracted; 129,908 points over 1875.84 d, white noise 4603 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 30.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.91351 d | 70570 | 3.73 | 67.83 | 1 | threshold (1 transit with data) |
| 96.11701 d | 70560 | 3.62 | 67.56 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, -4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 45.5σ (4453 and 71314 ppm): an eclipsing binary at 192.2340 d?) |
| 93.10033 d | 79720 | 1.85 | 54.83 | 1 | alias (1 transit with data) |
| 81.69845 d | 15480 | 2.89 | 30.8 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 51.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.9σ; odd/even depths differ by 57.3σ (1237 and 74456 ppm): an eclipsing binary at 163.3969 d?) |
| 68.0831 d | 14240 | 3.4 | 30.44 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 53.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 59.5σ; odd/even depths differ by 60.0σ (670 and 72425 ppm): an eclipsing binary at 136.1662 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1053 b subtracted; 65,014 points over 1470.42 d, white noise 129.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.92655 d | 160.3 | 7.04 | 14.04 | 13 | threshold (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 91.8; odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (101 and 227 ppm): an eclipsing binary at 159.8531 d?) |
| 93.74969 d | 314.1 | 2.05 | 13.39 | 13 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 10, 23.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 6.2σ (135 and 423 ppm): an eclipsing binary at 187.4994 d?) |
| 81.30048 d | 212.7 | 3 | 13.05 | 17 | threshold (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 53.8; odd/even depths differ by 10.3σ; odd/even depths differ by 10.1σ (40 and 372 ppm): an eclipsing binary at 162.6010 d?) |
| 84.08278 d | 249.7 | 2.51 | 12.85 | 15 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 65.2; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (331 and 173 ppm): an eclipsing binary at 168.1656 d?) |
| 0.9037403 d | 9.07 | 9.33 | 10.43 | 1508 | threshold (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

