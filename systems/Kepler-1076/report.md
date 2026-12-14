# Kepler-1076

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399955825 | 13 | 30 min, 2 min, 3 min | 168,942 | 2458711 to 2460559 |
| Kepler | kplr012301181 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1076 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 224 | folded (SNR 23.5) | — | 0.00966 +0.00023 −0.00022 | 89.65 +0.25 −0.34 | 0.106 +0.102 −0.075 | 17.18 +0.38 −0.31 | 2.731 +0.053 −0.055 | 93 +4 −4 | ok, 214 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 237 transits folded at one period: T0 2455687.10575 ± 0.0024, P 6.1472792 ± 0.0000347 d, 93.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1076 b folded, Kepler](figures/Kepler-1076_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1076 b subtracted; 168,047 points over 1847.82 d, white noise 3654 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.21576 d | 5970 | 1.27 | 9.163 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 80.99066 d | 5507 | 1.17 | 8.939 | 2 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (3132 and 9431 ppm): an eclipsing binary at 161.9813 d?) |
| 71.20067 d | 2502 | 2.1 | 8.165 | 4 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (1700 and 4586 ppm): an eclipsing binary at 142.4013 d?) |
| 87.64632 d | 3391 | 1.38 | 8.068 | 3 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 5.8σ; another planet's transit or a gap's edge?)) |
| 65.37143 d | 2414 | 3.19 | 8.054 | 3 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.6σ (1497 and 6723 ppm): an eclipsing binary at 130.7429 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1076 b subtracted; 65,057 points over 1470.42 d, white noise 119.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Listed: 2.185652 d (28.08 ppm, SNR 10.11, 613 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.185652 d | 28.08 | 2.05 | 10.11 | 613 | threshold (inconsistent depths: χ²/dof 1.3) |
| 4.371333 d | 36.47 | 1.71 | 8.508 | 303 | alias (inconsistent depths: χ²/dof 1.4) |
| 1.092808 d | 15.77 | 2 | 7.932 | 1224 | alias (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 5.2σ; odd/even depths differ by 5.5σ (5 and 27 ppm): an eclipsing binary at 2.1856 d?) |
| 6.55696 d | 37.15 | 1.97 | 7.537 | 205 | alias |
| 10.92824 d | 38.63 | 2.29 | 6.65 | 123 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

