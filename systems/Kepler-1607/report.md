# Kepler-1607

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272179260 | 8 | 30 min, 10 min, 2 min | 84,393 | 2458683 to 2460559 |
| Kepler | kplr007133294 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1607 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 7.95) | — | 0.00649 +0.00040 −0.00042 | 87.57 +0.77 −0.67 | 0.504 +0.104 −0.147 | 11.80 +0.66 −0.63 | 7.721 +0.344 −0.373 | 42 +5 −5 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455688.54250 ± 0.0104, P 13.6474995 ± 0.000338 d, 38 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1607 b folded, Kepler](figures/Kepler-1607_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1607 b subtracted; 84,032 points over 1875.84 d, white noise 7018 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.88342 d | 7971 | 2.38 | 6.691 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 77.12009 d | 7267 | 2.41 | 6.533 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 66.39767 d | 6913 | 3.1 | 6.53 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 21.19791 d | 4517 | 1.45 | 6.096 | 8 | candidate |
| 22.04063 d | 4234 | 1.6 | 6.058 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1607 b subtracted; 64,576 points over 1459.45 d, white noise 168.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.43795 d | 135.1 | 5.22 | 8.644 | 14 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 16.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.1σ (81 and 207 ppm): an eclipsing binary at 190.8759 d?) |
| 57.99275 d | 143.3 | 2.85 | 8.281 | 22 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 14.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (206 and 63 ppm): an eclipsing binary at 115.9855 d?) |
| 59.6504 d | 96.7 | 5.95 | 8.129 | 23 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (138 and 64 ppm): an eclipsing binary at 119.3008 d?) |
| 89.4603 d | 138.7 | 3.73 | 7.792 | 15 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 14.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (78 and 208 ppm): an eclipsing binary at 178.9206 d?) |
| 34.17752 d | 61.6 | 5.37 | 6.917 | 41 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 2, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (36 and 92 ppm): an eclipsing binary at 68.3550 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

