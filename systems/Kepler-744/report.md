# Kepler-744

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272597130 | 9 | 30 min, 2 min, 10 min | 110,603 | 2458683 to 2460559 |
| Kepler | kplr010154388 | 25 | 29 min, 59 s | 767,751 | 2454954 to 2456391 |

## Kepler-744 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 1.8) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | folded (SNR 30.4) | — | 0.01836 +0.00060 −0.00052 | 87.87 +0.19 −0.20 | 0.866 +0.019 −0.022 | 23.29 +1.52 −1.50 | 2.123 +0.044 −0.038 | 337 +22 −19 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455670.83325 ± 0.00182, P 12.0621592 ± 0.000053 d, 261 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-744 b folded, Kepler](figures/Kepler-744_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-744 b subtracted; 110,084 points over 1875.84 d, white noise 6795 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.83202 d | 10010 | 2.14 | 8.213 | 2 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.2σ (6977 and 18798 ppm): an eclipsing binary at 117.6640 d?) |
| 99.77597 d | 11930 | 1.41 | 7.466 | 2 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.0σ (7647 and 21447 ppm): an eclipsing binary at 199.5519 d?) |
| 67.5472 d | 5387 | 1.17 | 7.403 | 4 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 0, 5.6σ; another planet's transit or a gap's edge?)) |
| 84.2942 d | 12790 | 1.2 | 7.257 | 2 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (7842 and 22715 ppm): an eclipsing binary at 168.5884 d?) |
| 68.74161 d | 10930 | 1.41 | 6.833 | 2 | candidate (single event: one transit carries 72% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-744 b subtracted; 765,226 points over 1437.39 d, white noise 730.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.47558 d | 185.7 | 2.58 | 8.818 | 11 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 11, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.3σ (252 and 108 ppm): an eclipsing binary at 180.9512 d?) |
| 99.48896 d | 276.1 | 1.15 | 8.175 | 8 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 10, 15.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 3.9σ (161 and 427 ppm): an eclipsing binary at 198.9779 d?) |
| 45.22715 d | 105.5 | 3.07 | 8.148 | 24 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 23, 15.4σ; another planet's transit or a gap's edge?)) |
| 68.53058 d | 125.8 | 3.53 | 8.013 | 15 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 15, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (226 and 61 ppm): an eclipsing binary at 137.0612 d?) |
| 76.33262 d | 164.1 | 2.44 | 7.807 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, 18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (273 and 63 ppm): an eclipsing binary at 152.6652 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

