# Kepler-1084

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267749737 | 12 | 2 min | 197,233 | 2458683 to 2460559 |
| Kepler | kplr010857519 | 28 | 29 min, 59 s | 772,672 | 2454954 to 2456391 |

## Kepler-1084 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 135 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 598 | folded (SNR 29) | — | 0.00772 +0.00036 −0.00035 | 84.74 +3.17 −2.83 | 0.534 +0.165 −0.292 | 5.81 +0.79 −0.84 | 2.323 +0.069 −0.057 | 60 +6 −5 | ok, 129 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 641 transits folded at one period: T0 2455671.81251 ± 0.00201, P 2.0533412 ± 0.00000995 d, 58.3 ppm in the fold.

Kepler fit: 129 of 515 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-1084 b folded, Kepler](figures/Kepler-1084_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1084 b subtracted; 196,332 points over 1875.85 d, white noise 2808 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.5984 d | 1469 | 3.16 | 7.783 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 69.07965 d | 1264 | 4.4 | 7.686 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 83.93507 d | 1992 | 2.68 | 7.632 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 77.63336 d | 1283 | 2.26 | 6.944 | 4 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (741 and 1880 ppm): an eclipsing binary at 155.2667 d?) |
| 92.20718 d | 1637 | 3.17 | 6.865 | 2 | candidate (single event: one transit carries 86% of the SNR²; odd/even depths differ by 3.0σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1084 b subtracted; 769,621 points over 1437.39 d, white noise 73.44 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.87671 d | 116.8 | 2.81 | 7.997 | 11 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 11, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.2σ (164 and 71 ppm): an eclipsing binary at 195.7534 d?) |
| 88.13835 d | 99.89 | 2.71 | 7.799 | 15 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 13, 13.2σ; another planet's transit or a gap's edge?)) |
| 79.1875 d | 87.78 | 2.84 | 7.026 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 14, 13.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (44 and 139 ppm): an eclipsing binary at 158.3750 d?) |
| 90.53114 d | 53.25 | 10.9 | 6.999 | 15 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 12, 7.0σ; another planet's transit or a gap's edge?)) |
| 61.3547 d | 71.14 | 3.16 | 6.792 | 20 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 10.8; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (34 and 105 ppm): an eclipsing binary at 122.7094 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

