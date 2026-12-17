# Kepler-235

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120765183 | 2 | 2 min | 34,484 | 2460480 to 2460533 |
| Kepler | kplr004139816 | 28 | 29 min, 59 s | 908,456 | 2454965 to 2456424 |

## Kepler-235 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 344 | folded (SNR 59.4) | — | 0.03667 +0.00079 −0.00085 | 87.52 +0.42 −0.43 | 0.522 +0.064 −0.072 | 12.03 +0.56 −0.52 | 1.900 +0.037 −0.032 | 1345 +58 −62 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 372 transits folded at one period: T0 2455693.06441 ± 0.00159, P 3.3402192 ± 0.0000126 d, 1360 ppm in the fold.

Kepler fit: 90 of 180 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-235 b folded, Kepler](figures/Kepler-235_b_kepler_fold.svg)

## Kepler-235 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 12.4) | — | 0.02038 +0.00110 −0.00099 | 88.39 +0.29 −0.24 | 0.600 +0.068 −0.091 | 21.29 +0.99 −0.95 | 2.315 +0.120 −0.106 | 416 +46 −39 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 163 transits folded at one period: T0 2455697.28102 ± 0.00192, P 7.8249841 ± 0.0000357 d, 390 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-235 c folded, Kepler](figures/Kepler-235_c_kepler_fold.svg)

## Kepler-235 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.96) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 28.5) | — | 0.03630 +0.00084 −0.00090 | 89.10 +0.11 −0.11 | 0.623 +0.046 −0.056 | 39.50 +1.81 −1.63 | 3.209 +0.082 −0.074 | 1318 +62 −64 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455702.63875 ± 0.00266, P 20.0604403 ± 0.000127 d, 1220 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-235 d folded, Kepler](figures/Kepler-235_d_kepler_fold.svg)

## Kepler-235 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 17.4) | — | 0.03069 +0.00096 −0.00105 | 89.61 +0.11 −0.09 | 0.477 +0.079 −0.114 | 69.42 +3.54 −2.96 | 4.637 +0.119 −0.108 | 942 +60 −63 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455691.00072 ± 0.00399, P 46.1842871 ± 0.000437 d, 891 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-235 e folded, Kepler](figures/Kepler-235_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-235 b, Kepler-235 c, Kepler-235 d, Kepler-235 e subtracted; 34,246 points over 53.2487 d, white noise 101900 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.99382 d | 78140 | 3.75 | 7.88 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 15.91113 d | 65820 | 2.74 | 7.418 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 12.97064 d | 40190 | 3.34 | 6.899 | 4 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 3, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.7σ (24814 and 69358 ppm): an eclipsing binary at 25.9413 d?) |
| 15.58015 d | 75040 | 1 | 6.656 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (49628 and 184476 ppm): an eclipsing binary at 31.1603 d?) |
| 16.49211 d | 96160 | 1.31 | 6.493 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (49991 and 166914 ppm): an eclipsing binary at 32.9842 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-235 b, Kepler-235 c, Kepler-235 d, Kepler-235 e subtracted; 906,413 points over 1459.46 d, white noise 3497 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.22374 d | 867.7 | 1.87 | 7.782 | 14 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 11.1σ; another planet's transit or a gap's edge?)) |
| 85.65208 d | 724.3 | 2.45 | 7.621 | 14 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (1263 and 321 ppm): an eclipsing binary at 171.3042 d?) |
| 72.58506 d | 791.9 | 1.82 | 7.335 | 15 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (1154 and 413 ppm): an eclipsing binary at 145.1701 d?) |
| 93.44915 d | 820.7 | 1.82 | 7.268 | 14 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 11.2σ; another planet's transit or a gap's edge?)) |
| 88.06966 d | 852.6 | 1.79 | 7.113 | 12 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 1, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (1697 and 315 ppm): an eclipsing binary at 176.1393 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

