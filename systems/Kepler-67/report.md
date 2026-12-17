# Kepler-67

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009532052 | 13 | 29 min | 50,857 | 2455277 to 2456424 |

## Kepler-67 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 70 | folded (SNR 28.3) | — | 0.03094 +0.00070 −0.00067 | 89.56 +0.30 −0.30 | 0.246 +0.147 −0.165 | 32.12 +0.98 −1.52 | 3.737 +0.052 −0.049 | 957 +44 −41 | ok, 70 windows |

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455847.63486 ± 0.00324, P 15.7258564 ± 0.000154 d, 953 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-67 b folded, Kepler](figures/Kepler-67_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-67 b subtracted; 50,670 points over 1147.45 d, white noise 689.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.5872 d | 625.4 | 2.87 | 7.983 | 17 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (327 and 967 ppm): an eclipsing binary at 115.1744 d?) |
| 88.4235 d | 877 | 1.79 | 7.58 | 12 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 8, 11.2σ; another planet's transit or a gap's edge?)) |
| 64.46291 d | 931.4 | 1.26 | 7.56 | 8 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 11, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (1381 and 480 ppm): an eclipsing binary at 128.9258 d?) |
| 84.12013 d | 719.9 | 2.78 | 7.365 | 11 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 8, 11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |
| 86.37684 d | 742.4 | 2.38 | 7.336 | 12 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 8, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (239 and 1099 ppm): an eclipsing binary at 172.7537 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

