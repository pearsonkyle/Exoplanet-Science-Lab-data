# Kepler-749

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008125580 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-749 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 78 | folded (SNR 32.5) | — | 0.03566 +0.00093 −0.00095 | 89.02 +0.15 −0.13 | 0.595 +0.055 −0.066 | 35.00 +1.74 −1.70 | 3.208 +0.067 −0.065 | 1271 +67 −67 | ok, 76 windows |

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455702.67888 ± 0.00258, P 17.3170932 ± 0.000106 d, 1220 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-749 b folded, Kepler](figures/Kepler-749_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-749 b subtracted; 64,596 points over 1459.45 d, white noise 712.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.10642 d | 1899 | 0.693 | 11.08 | 0 | residue (0 transits with data) |
| 88.05291 d | 1319 | 1.4 | 10.41 | 11 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 7.5σ (2598 and 625 ppm): an eclipsing binary at 176.1058 d?) |
| 75.67641 d | 1202 | 1.3 | 9.502 | 10 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, 16.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.5σ; odd/even depths differ by 7.5σ (2447 and 467 ppm): an eclipsing binary at 151.3528 d?) |
| 55.89308 d | 1138 | 0.843 | 9.378 | 0 | residue (0 transits with data) |
| 34.37738 d | 1067 | 0.657 | 8.909 | 0 | residue (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

