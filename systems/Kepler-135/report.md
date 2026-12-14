# Kepler-135

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122450088 | 7 | 30 min, 10 min, 3 min, 2 min | 45,812 | 2458683 to 2460367 |
| Kepler | kplr003642289 | 19 | 29 min, 59 s | 229,423 | 2454954 to 2456424 |

## Kepler-135 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 201 | folded (SNR 59.4) | — | 0.01294 +0.00021 −0.00026 | 87.54 +0.54 −0.47 | 0.450 +0.069 −0.085 | 10.49 +0.40 −0.38 | 3.963 +0.072 −0.044 | 167 +5 −7 | ok, 208 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 228 transits folded at one period: T0 2455689.00297 ± 0.00343, P 6.0025272 ± 0.0000485 d, 168 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-135 b folded, Kepler](figures/Kepler-135_b_kepler_fold.svg)

## Kepler-135 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 17.1) | — | 0.00776 +0.00022 −0.00025 | 88.53 +0.47 −0.37 | 0.416 +0.082 −0.121 | 16.15 +0.60 −0.66 | 4.981 +0.120 −0.111 | 60 +4 −4 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455684.20330 ± 0.00427, P 11.4486445 ± 0.000115 d, 56.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-135 c folded, Kepler](figures/Kepler-135_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-135 b, Kepler-135 c subtracted; 45,591 points over 1684.05 d, white noise 2205 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.36921 d | 17600 | 4 | 36.46 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 7, -16.8σ; another planet's transit or a gap's edge?)) |
| 60.9128 d | 17580 | 4 | 36.45 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, -16.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.8σ; odd/even depths differ by 23.7σ (6208 and 29047 ppm): an eclipsing binary at 121.8256 d?) |
| 69.16275 d | 17530 | 4 | 35.34 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 10, -17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.6σ; odd/even depths differ by 24.6σ (29047 and 4638 ppm): an eclipsing binary at 138.3255 d?) |
| 70.32142 d | 14820 | 4.75 | 32.52 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, -15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.5σ; odd/even depths differ by 21.5σ (24033 and 4442 ppm): an eclipsing binary at 140.6428 d?) |
| 83.10713 d | 14820 | 4.75 | 32.52 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 8, -15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.5σ; odd/even depths differ by 21.5σ (24033 and 4442 ppm): an eclipsing binary at 166.2143 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-135 b, Kepler-135 c subtracted; 228,862 points over 1470.42 d, white noise 97.94 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.057163 d | 25.99 | 0.91 | 5.574 | 29 | alias |
| 4.151429 d | 14.35 | 2.66 | 5.26 | 302 | alias |
| 2.913545 d | 21 | 0.887 | 5.242 | 40 | alias |
| 1.155294 d | 22.27 | 0.295 | 5.078 | 103 | alias |
| 2.114672 d | 9.141 | 2.94 | 4.941 | 597 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

