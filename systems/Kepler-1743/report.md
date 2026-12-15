# Kepler-1743

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290035649 | 11 | 30 min, 10 min, 2 min | 96,260 | 2458683 to 2460559 |
| Kepler | kplr010794087 | 17 | 29 min, 59 s | 149,371 | 2454954 to 2456424 |

## Kepler-1743 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | folded (SNR 20) | — | 0.00642 +0.00017 −0.00018 | 88.95 +0.73 −0.94 | 0.170 +0.141 −0.117 | 9.21 +0.20 −0.29 | 6.276 +0.087 −0.093 | 41 +2 −2 | ok, 156 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455690.40417 ± 0.00575, P 7.6497267 ± 0.000104 d, 39.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1743 b folded, Kepler](figures/Kepler-1743_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1743 b subtracted; 95,732 points over 1875.82 d, white noise 1097 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.96203 d | 828.8 | 5.84 | 6.978 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 51.34527 d | 734.3 | 4.15 | 6.866 | 6 | candidate |
| 95.14872 d | 1241 | 4.51 | 6.744 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 60.97792 d | 750.2 | 5.85 | 6.54 | 5 | alias (single event: one transit carries 67% of the SNR²) |
| 99.89534 d | 500 | 7.42 | 5.271 | 4 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 7, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 4.0σ (208 and 1019 ppm): an eclipsing binary at 199.7907 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1743 b subtracted; 148,811 points over 1470.43 d, white noise 75.19 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Listed: 86.74497 d (267 ppm, SNR 12.12, 2 transits); 68.27119 d (184.8 ppm, SNR 11.45, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.67353 d | 347 | 0.685 | 14.9 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 15, 27.7σ; another planet's transit or a gap's edge?)) |
| 86.74497 d | 267 | 0.663 | 12.12 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 16, 30.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.8σ; odd/even depths differ by 12.3σ (74 and 664 ppm): an eclipsing binary at 173.4899 d?) |
| 81.11671 d | 207.6 | 0.927 | 11.47 | 1 | threshold (1 transit with data) |
| 68.27119 d | 184.8 | 0.875 | 11.45 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 21, 24.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.4σ; odd/even depths differ by 6.0σ (272 and 85 ppm): an eclipsing binary at 136.5424 d?) |
| 47.38657 d | 162.7 | 0.787 | 10.11 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 31, 28.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

