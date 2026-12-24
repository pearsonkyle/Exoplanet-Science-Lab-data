# Kepler-1488

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399825584 | 13 | 30 min, 2 min | 168,320 | 2458683 to 2460559 |
| Kepler | kplr011754430 | 15 | 29 min | 51,973 | 2454954 to 2456424 |

## Kepler-1488 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 18.7) | — | 0.01110 +0.00032 −0.00031 | 88.95 +0.25 −0.22 | 0.484 +0.078 −0.101 | 26.44 +1.29 −1.23 | 10.230 +0.242 −0.305 | 123 +7 −7 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 32 transits folded at one period: T0 2455676.56276 ± 0.00882, P 39.8181971 ± 0.000827 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1488 b folded, Kepler](figures/Kepler-1488_b_kepler_fold.svg)

## Kepler-1488 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 11.8) | — | 0.00662 +0.00029 −0.00029 | 88.02 +1.35 −1.27 | 0.264 +0.154 −0.178 | 7.57 +0.31 −0.29 | 5.994 +0.233 −0.227 | 44 +4 −4 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455689.00172 ± 0.0051, P 6.1582923 ± 0.000074 d, 40.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1488 c folded, Kepler](figures/Kepler-1488_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1488 b, Kepler-1488 c subtracted; 167,476 points over 1875.84 d, white noise 4538 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.93. Listed: 92.94945 d (6023 ppm, SNR 14.48, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.94945 d | 6023 | 5.5 | 14.48 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.4σ; odd/even depths differ by 14.4σ (2266 and 15564 ppm): an eclipsing binary at 185.8989 d?) |
| 80.98561 d | 4088 | 5.97 | 12.58 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.9σ; odd/even depths differ by 10.9σ (653 and 7736 ppm): an eclipsing binary at 161.9712 d?) |
| 65.99635 d | 5721 | 4.6 | 12.51 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 12.4σ; another planet's transit or a gap's edge?)) |
| 62.37523 d | 2724 | 5.98 | 11.32 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.2σ (1305 and 4272 ppm): an eclipsing binary at 124.7505 d?) |
| 74.79155 d | 3814 | 5.09 | 10.94 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 14.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (1604 and 6300 ppm): an eclipsing binary at 149.5831 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1488 b, Kepler-1488 c subtracted; 51,812 points over 1470.42 d, white noise 133.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.54604 d | 262.3 | 2.21 | 12.81 | 13 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.1σ; odd/even depths differ by 11.1σ (590 and 105 ppm): an eclipsing binary at 175.0921 d?) |
| 86.37038 d | 279.3 | 1.81 | 12.28 | 12 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 1, 23.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.4σ; odd/even depths differ by 10.1σ (604 and 119 ppm): an eclipsing binary at 172.7408 d?) |
| 76.68348 d | 282.9 | 1.8 | 11.81 | 10 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 1, 23.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.8σ (440 and 63 ppm): an eclipsing binary at 153.3670 d?) |
| 43.76829 d | 191.3 | 1.87 | 11.76 | 24 | residue (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 2, 25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.4σ (70 and 310 ppm): an eclipsing binary at 87.5366 d?) |
| 63.50665 d | 240.1 | 1.83 | 11.61 | 14 | residue (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 53.0; odd/even depths differ by 7.5σ; odd/even depths differ by 6.7σ (390 and 112 ppm): an eclipsing binary at 127.0133 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
