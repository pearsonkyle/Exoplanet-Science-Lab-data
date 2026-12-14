# Kepler-132

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006021275 | 27 | 29 min, 59 s | 843,486 | 2454954 to 2456391 |

## Kepler-132 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 154 | folded (SNR 35.9) | — | 0.00944 +0.00043 −0.00035 | 87.77 +1.50 −1.46 | 0.491 +0.198 −0.308 | 12.76 +1.57 −2.09 | 3.280 +0.064 −0.083 | 89 +8 −6 | ok, 77 windows |

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455675.28677 ± 0.00283, P 6.1781487 ± 0.0000422 d, 87.4 ppm in the fold.

Kepler fit: 77 of 153 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-132 b folded, Kepler](figures/Kepler-132_b_kepler_fold.svg)

## Kepler-132 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 148 | folded (SNR 41.7) | — | 0.01057 +0.00039 −0.00035 | 87.71 +1.35 −1.35 | 0.517 +0.176 −0.277 | 12.93 +1.69 −2.03 | 3.286 +0.057 −0.041 | 112 +8 −7 | ok, 74 windows |

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455669.79032 ± 0.00293, P 6.4149208 ± 0.0000453 d, 103 ppm in the fold.

Kepler fit: 74 of 147 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-132 c folded, Kepler](figures/Kepler-132_c_kepler_fold.svg)

## Kepler-132 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 55 | folded (SNR 37.2) | — | 0.01460 +0.00131 −0.00203 | 87.93 +1.08 −0.74 | 0.845 +0.065 −0.240 | 23.41 +11.46 −4.90 | 3.295 +0.093 −0.097 | 213 +40 −55 | ok, 53 windows |

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455678.79701 ± 0.00253, P 18.0102495 ± 0.00011 d, 159 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-132 d folded, Kepler](figures/Kepler-132_d_kepler_fold.svg)

## Kepler-132 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | folded (SNR 11.8) | — | 0.01218 +0.00088 −0.00085 | 89.39 +0.17 −0.15 | 0.908 +0.033 −0.068 | 84.68 +24.95 −13.80 | 4.471 +0.191 −0.275 | 148 +22 −20 | ok, 7 windows |

Kepler: too shallow to time transit by transit; all 13 transits folded at one period: T0 2455623.65458 ± 0.00393, P 110.2861729 ± 0.00105 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-132 e folded, Kepler](figures/Kepler-132_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-132 b, Kepler-132 c, Kepler-132 d, Kepler-132 e subtracted; 840,851 points over 1437.39 d, white noise 310.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.98405 d | 169.5 | 2.19 | 16.68 | 12 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 260.6; odd/even depths differ by 8.5σ; odd/even depths differ by 8.6σ (260 and 86 ppm): an eclipsing binary at 161.9681 d?) |
| 75.20103 d | 172 | 2.51 | 16.46 | 11 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 50.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.3σ; odd/even depths differ by 10.4σ (52 and 272 ppm): an eclipsing binary at 150.4021 d?) |
| 88.16184 d | 146.5 | 2.65 | 15.53 | 12 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 12, 46.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.6σ; odd/even depths differ by 12.5σ (29 and 265 ppm): an eclipsing binary at 176.3237 d?) |
| 76.22618 d | 152.1 | 2.32 | 14.79 | 12 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, 51.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.0σ; odd/even depths differ by 15.0σ (346 and 29 ppm): an eclipsing binary at 152.4524 d?) |
| 78.92459 d | 144.7 | 2.35 | 14.42 | 12 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, 51.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.9σ; odd/even depths differ by 11.0σ (255 and 34 ppm): an eclipsing binary at 157.8492 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

