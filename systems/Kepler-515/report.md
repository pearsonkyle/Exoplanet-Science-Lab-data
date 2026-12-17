# Kepler-515

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 406997913 | 13 | 30 min, 2 min, 3 min | 186,919 | 2458683 to 2460584 |
| Kepler | kplr012785320 | 23 | 29 min, 59 s | 399,489 | 2454954 to 2456424 |

## Kepler-515 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 32.2) | — | 0.01699 +0.00039 −0.00038 | 88.72 +0.08 −0.08 | 0.803 +0.019 −0.021 | 36.04 +1.40 −1.29 | 2.639 +0.054 −0.058 | 289 +13 −13 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455690.07398 ± 0.00225, P 19.9637359 ± 0.000106 d, 227 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-515 b folded, Kepler](figures/Kepler-515_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-515 b subtracted; 185,928 points over 1900.97 d, white noise 5551 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.86296 d | 23680 | 3.07 | 44.69 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -27.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.6σ; odd/even depths differ by 35.5σ (39840 and 1787 ppm): an eclipsing binary at 147.7259 d?) |
| 69.87009 d | 23860 | 3.15 | 44.5 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, -28.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 36.1σ; odd/even depths differ by 35.9σ (-95 and 39362 ppm): an eclipsing binary at 139.7402 d?) |
| 72.32967 d | 17980 | 3.25 | 39.53 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 25, 30.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 25.5σ (26014 and 950 ppm): an eclipsing binary at 144.6593 d?) |
| 76.73777 d | 17850 | 3 | 39.07 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, 31.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.7σ; odd/even depths differ by 23.7σ (1978 and 25208 ppm): an eclipsing binary at 153.4755 d?) |
| 96.65625 d | 16790 | 3.35 | 38.97 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, 32.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-515 b subtracted; 398,380 points over 1470.42 d, white noise 114.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Listed: 57.38356 d (180.7 ppm, SNR 17.42, 21 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.38356 d | 180.7 | 3.55 | 17.42 | 21 | threshold |
| 28.69138 d | 82.04 | 3.46 | 11.33 | 43 | alias (inconsistent depths: χ²/dof 5.0; odd/even depths differ by 13.1σ; odd/even depths differ by 12.6σ (181 and -1 ppm): an eclipsing binary at 57.3828 d?) |
| 19.12779 d | 54.35 | 3.57 | 9.345 | 65 | alias (inconsistent depths: χ²/dof 4.4) |
| 14.34612 d | 42.45 | 3.22 | 8.012 | 88 | alias (inconsistent depths: χ²/dof 3.3; odd/even depths differ by 7.3σ; odd/even depths differ by 7.1σ (83 and 7 ppm): an eclipsing binary at 28.6922 d?) |
| 38.25529 d | 65.29 | 3.51 | 7.9 | 32 | alias (inconsistent depths: χ²/dof 4.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

