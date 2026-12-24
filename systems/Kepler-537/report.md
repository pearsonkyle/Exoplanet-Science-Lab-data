# Kepler-537

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267673013 | 14 | 30 min, 10 min, 3 min, 2 min | 145,151 | 2458683 to 2460584 |
| Kepler | kplr012404954 | 17 | 29 min, 59 s | 91,078 | 2454965 to 2456424 |

## Kepler-537 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 107 | not recovered (fold SNR 3.99) | — | — | — | — | — | — | — | not run |
| Kepler | 404 | folded (SNR 44) | — | 0.01247 +0.00021 −0.00018 | 89.20 +0.56 −0.69 | 0.135 +0.113 −0.094 | 9.66 +0.16 −0.21 | 2.576 +0.032 −0.036 | 156 +5 −4 | ok, 375 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 430 transits folded at one period: T0 2455692.75885 ± 0.0021, P 3.2475511 ± 0.0000162 d, 176 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-537 b folded, Kepler](figures/Kepler-537_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-537 b subtracted; 144,329 points over 1900.97 d, white noise 4185 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.95672 d | 24990 | 0.395 | 17.4 | 1 | alias (1 transit with data) |
| 61.17355 d | 15790 | 0.348 | 13.58 | 2 | alias (odd/even depths differ by 9.6σ (3152 and 25822 ppm): an eclipsing binary at 122.3471 d?) |
| 85.08728 d | 13630 | 0.388 | 13.03 | 3 | alias (odd/even depths differ by 11.6σ (27964 and 3556 ppm): an eclipsing binary at 170.1746 d?) |
| 95.48572 d | 11380 | 0.403 | 12.38 | 4 | alias (odd/even depths differ by 3.4σ) |
| 83.91862 d | 3706 | 1.51 | 7.772 | 4 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 19, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-537 b subtracted; 90,754 points over 1459.45 d, white noise 129.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Listed: 96.2207 d (155.6 ppm, SNR 10.51, 11 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.68811 d | 136.5 | 5.9 | 10.53 | 12 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 12, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (61 and 215 ppm): an eclipsing binary at 199.3762 d?) |
| 96.2207 d | 155.6 | 5.21 | 10.51 | 11 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 13, 15.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 6.5σ (255 and 61 ppm): an eclipsing binary at 192.4414 d?) |
| 90.13706 d | 88.11 | 8.57 | 9.41 | 14 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 14, 18.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (30 and 147 ppm): an eclipsing binary at 180.2741 d?) |
| 67.17527 d | 78.71 | 7.76 | 9.25 | 19 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 18, 19.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (38 and 121 ppm): an eclipsing binary at 134.3505 d?) |
| 47.40942 d | 72.3 | 5.87 | 8.415 | 29 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 26, 18.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.2σ (40 and 113 ppm): an eclipsing binary at 94.8188 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
