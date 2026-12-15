# Kepler-1772

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122062591 | 8 | 30 min, 10 min, 2 min | 70,172 | 2458683 to 2460533 |
| Kepler | kplr004149450 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1772 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 417 | folded (SNR 42.4) | — | 0.01145 +0.00024 −0.00024 | 83.03 +0.86 −0.90 | 0.607 +0.047 −0.054 | 4.99 +0.20 −0.22 | 4.030 +0.066 −0.056 | 131 +5 −5 | ok, 413 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 449 transits folded at one period: T0 2455693.39073 ± 0.00339, P 3.2150948 ± 0.0000259 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1772 b folded, Kepler](figures/Kepler-1772_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1772 b subtracted; 69,833 points over 1849.77 d, white noise 4860 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 25.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.48574 d | 305000 | 0.913 | 68.51 | 0 | threshold (0 transits with data) |
| 80.71624 d | 25540 | 7.06 | 35.15 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 47.3σ; another planet's transit or a gap's edge?)) |
| 98.88645 d | 25940 | 7.06 | 34.84 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 47.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 54.0σ; odd/even depths differ by 53.8σ (4466 and 99975 ppm): an eclipsing binary at 197.7729 d?) |
| 65.28315 d | 58280 | 0.721 | 28.82 | 1 | alias (1 transit with data) |
| 97.78111 d | 20590 | 5.95 | 25.37 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 33.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.0σ; odd/even depths differ by 39.8σ (3265 and 76501 ppm): an eclipsing binary at 195.5622 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1772 b subtracted; 64,593 points over 1459.45 d, white noise 139.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Listed: 99.1011 d (119.9 ppm, SNR 8.786, 15 transits); 86.80266 d (133.8 ppm, SNR 8.256, 15 transits); 97.16069 d (176.7 ppm, SNR 7.946, 13 transits); 72.87693 d (102.2 ppm, SNR 7.92, 17 transits); 82.12914 d (148.2 ppm, SNR 7.748, 14 transits); 67.26889 d (112.5 ppm, SNR 7.725, 20 transits); 89.31016 d (167.1 ppm, SNR 7.626, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.1011 d | 119.9 | 4.35 | 8.786 | 15 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 4, 16.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (58 and 173 ppm): an eclipsing binary at 198.2022 d?) |
| 86.80266 d | 133.8 | 3.16 | 8.256 | 15 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 5, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.4σ (244 and 64 ppm): an eclipsing binary at 173.6053 d?) |
| 97.16069 d | 176.7 | 1.99 | 7.946 | 13 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 4, 15.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (91 and 252 ppm): an eclipsing binary at 194.3214 d?) |
| 72.87693 d | 102.2 | 4.26 | 7.92 | 17 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 6, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.0σ (58 and 162 ppm): an eclipsing binary at 145.7539 d?) |
| 82.12914 d | 148.2 | 2.43 | 7.748 | 14 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 5, 17.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (269 and 34 ppm): an eclipsing binary at 164.2583 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

